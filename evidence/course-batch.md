# 신규 수강 기록 JDBC 배치 저장

기존 수강 기록과 대조해 새로 들어온 행만 골라 저장소에 전달합니다. 저장소는 각 행의 성적·학점·재수강 여부를 파라미터로 바인딩합니다. 값이 없는 점수와 0점을 구분하기 위해 SQL NULL을 명시합니다.

원본 커밋 `c4c3d229522606a655c4684a1f773f51494e3272`. 각 코드 블록은 표시한 행을 그대로 발췌했습니다.

## 신규 행을 고르고 INSERT 구간을 계측하는 코드

원본 `src/main/java/com/chukchuk/haksa/application/portal/SyncAcademicRecordService.java` · 133–153행.

```java
        long offeringMappingStartNs = System.nanoTime();
        List<StudentCourseBulkRow> newStudentCourses = newEnrollments.stream()
                .filter(e -> !existingOfferingIds.contains((long) e.getOfferingId()))
                .map(e -> {
                    CourseOffering off = offerings.get((long) e.getOfferingId());
                    if (off == null) {
                        log.error("CourseOffering이 존재하지 않는 과목 정보입니다. offeringId={}", e.getOfferingId());
                        return null;
                    }
                    return StudentCourseBulkRow.from(e);
                })
                .filter(Objects::nonNull)
                .toList();
        offeringFetchMs += elapsedMs(offeringMappingStartNs);

        long insertMs = 0L;
        if (!newStudentCourses.isEmpty()) {
            long insertStartNs = System.nanoTime();
            studentCourseBulkRepository.insertAll(newStudentCourses);
            insertMs = elapsedMs(insertStartNs);
        }
```

## 배치 INSERT 구현

원본 `src/main/java/com/chukchuk/haksa/domain/academic/record/repository/StudentCourseBulkRepositoryImpl.java` · 14–69행.

```java
@Repository
public class StudentCourseBulkRepositoryImpl implements StudentCourseBulkRepository {

    private static final String INSERT_SQL = """
            INSERT INTO student_courses
            (student_id, offering_id, grade, points, is_retake, original_score, is_retake_deleted, created_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            """;

    private final JdbcTemplate jdbcTemplate;

    public StudentCourseBulkRepositoryImpl(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    @Override
    public void insertAll(List<StudentCourseBulkRow> rows) {
        if (rows == null || rows.isEmpty()) {
            return;
        }

        Instant createdAt = Instant.now();
        jdbcTemplate.batchUpdate(INSERT_SQL, new BatchPreparedStatementSetter() {
            @Override
            public void setValues(PreparedStatement ps, int i) throws SQLException {
                StudentCourseBulkRow row = rows.get(i);
                ps.setObject(1, row.studentId());
                ps.setLong(2, row.offeringId());
                GradeType gradeType = row.gradeType();
                if (gradeType != null) {
                    ps.setString(3, gradeType.getValue());
                } else {
                    ps.setNull(3, java.sql.Types.VARCHAR);
                }
                if (row.points() != null) {
                    ps.setInt(4, row.points());
                } else {
                    ps.setNull(4, java.sql.Types.INTEGER);
                }
                ps.setBoolean(5, row.isRetake());
                if (row.originalScore() != null) {
                    ps.setInt(6, row.originalScore());
                } else {
                    ps.setNull(6, java.sql.Types.INTEGER);
                }
                ps.setBoolean(7, row.isRetakeDeleted());
                ps.setTimestamp(8, Timestamp.from(createdAt));
            }

            @Override
            public int getBatchSize() {
                return rows.size();
            }
        });
    }
}
```
