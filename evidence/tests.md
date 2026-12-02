# 동기화 경로와 저장 결과를 확인하는 테스트

서비스 테스트는 신규 수강 기록이 배치 저장소로 전달되는지 확인합니다. 별도의 H2 테스트는 한 행을 저장한 뒤 DB에서 건수와 성적을 다시 읽어 검증합니다. 개발 서버에서 측정한 50건의 처리 시간은 README에 따로 정리했습니다.

원본 커밋 `c4c3d229522606a655c4684a1f773f51494e3272`. 각 코드 블록은 표시한 행을 그대로 발췌했습니다.

## 서비스 테스트에서 확인하는 호출

원본 `src/test/java/com/chukchuk/haksa/application/portal/SyncAcademicRecordServiceTest.java` · 135–143행.

```java
        service.executeWithPortalData(userId, new PortalData(
                null,
                sampleAcademicData(),
                sampleCurriculumData()
        ));

        verify(studentCourseBulkRepository).insertAll(argThat(rows -> rows.size() == 1));
        verify(studentCourseRepository, never()).saveAll(any());
    }
```

## H2 저장 결과 검증

원본 `src/test/java/com/chukchuk/haksa/domain/academic/record/repository/StudentCourseBulkRepositoryImplTest.java` · 69–97행.

```java
    @Test
    void insertAll_insertsAllRowsInSingleBatch() {
        UUID studentId = UUID.randomUUID();
        StudentCourseBulkRow row = new StudentCourseBulkRow(
                studentId,
                10L,
                GradeType.A0,
                3,
                false,
                95,
                false
        );

        studentCourseBulkRepository.insertAll(List.of(row));

        Integer count = jdbcTemplate.queryForObject(
                "SELECT COUNT(*) FROM student_courses WHERE student_id = ?",
                Integer.class,
                studentId
        );
        assertThat(count).isEqualTo(1);

        String storedGrade = jdbcTemplate.queryForObject(
                "SELECT grade FROM student_courses WHERE student_id = ?",
                String.class,
                studentId
        );
        assertThat(storedGrade).isEqualTo(GradeType.A0.getValue());
    }
```
