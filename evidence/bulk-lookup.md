# 교수·과목·개설 강좌 일괄 조회

같은 교수가 여러 수강 기록에 나와도 교수 테이블을 매번 다시 조회할 필요는 없습니다. 수강 기록을 순회하기 전에 이름을 모아 기존 교수를 한 번에 읽고, 없는 교수만 저장합니다. 과목과 개설 강좌도 먼저 모아서 처리합니다.

원본 커밋 `c4c3d229522606a655c4684a1f773f51494e3272`. 각 코드 블록은 표시한 행을 그대로 발췌했습니다.

## 교수와 과목을 모아 조회하는 호출부

원본 `src/main/java/com/chukchuk/haksa/application/portal/SyncAcademicRecordService.java` · 186–202행.

```java
    private CurriculumProcessingResult processCurriculumData(PortalCurriculumData curriculumData, PortalAcademicData academicData, UUID studentId) {
        long curriculumMergeStartNs = System.nanoTime();
        Map<OfferingKey, MergedOfferingAcademic> mergedOfferings = mergeOfferingsAndAcademic(curriculumData, academicData);
        long curriculumMergeMs = elapsedMs(curriculumMergeStartNs);

        Set<String> professorNames = mergedOfferings.keySet().stream()
                .map(OfferingKey::professorName)
                .collect(Collectors.toSet());
        professorNames.add(DEFAULT_PROFESSOR_NAME);
        long professorLoadStart = System.nanoTime();
        Map<String, Professor> professors = professorService.getOrCreateAll(professorNames);
        long professorMapMs = elapsedMs(professorLoadStart);

        Map<String, String> courseCodeToName = extractCourseNames(curriculumData, mergedOfferings);
        long courseLoadStart = System.nanoTime();
        Map<String, Course> courses = courseService.getOrCreateCourses(courseCodeToName);
        long courseMapMs = elapsedMs(courseLoadStart);
```

## 기존 교수와 새 교수 구분

원본 `src/main/java/com/chukchuk/haksa/domain/professor/service/ProfessorService.java` · 31–63행.

```java
    @Transactional
    public Map<String, Professor> getOrCreateAll(Collection<String> professorNames) {
        if (professorNames == null || professorNames.isEmpty()) {
            return Collections.emptyMap();
        }

        Set<String> uniqueNames = professorNames.stream()
                .filter(name -> name != null && !name.isBlank())
                .collect(Collectors.toSet());
        if (uniqueNames.isEmpty()) {
            return Collections.emptyMap();
        }

        List<Professor> existing = professorRepository.findByProfessorNameIn(uniqueNames);
        Map<String, Professor> result = new HashMap<>();
        for (Professor professor : existing) {
            result.put(professor.getProfessorName(), professor);
        }

        List<Professor> toCreate = uniqueNames.stream()
                .filter(name -> !result.containsKey(name))
                .map(Professor::new)
                .toList();

        if (!toCreate.isEmpty()) {
            List<Professor> saved = professorRepository.saveAll(toCreate);
            for (Professor professor : saved) {
                result.put(professor.getProfessorName(), professor);
            }
        }

        return result;
    }
```

## 개설 강좌 일괄 처리 호출

원본 `src/main/java/com/chukchuk/haksa/application/portal/SyncAcademicRecordService.java` · 237–240행.

```java
        long offeringLoadStart = System.nanoTime();
        Map<CourseOfferingService.CourseOfferingKey, CourseOffering> offeringEntities =
                courseOfferingService.getOrCreateAll(offeringCommands);
        long courseGetOrCreateMs = elapsedMs(offeringLoadStart);
```
