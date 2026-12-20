# project-director

[English](README.en.md) · [한글 지침](skills/project-director/SKILL.ko.md) · [영문 정본](skills/project-director/SKILL.md)

여러 업무의 감독을 명시적으로 맡길 때 사용합니다. 프로젝트가 정한 이슈 트래커에서 사용자 결정을 작업 세션에 맡깁니다. 작업 세션이 검증과 병합까지 책임지고, 감독은 결과를 전달합니다. 단일 작업이나 현황 조회에는 적용하지 않습니다.

Project Legibility에서 이 스킬을 제공하는 버전을 설치한 뒤 Codex에서 다음처럼 호출합니다.

> $project-legibility:project-director 출시 준비 세 업무를 기존 보드에서 감독해 줘. 사용자 판단이 필요한 것만 모아 줘.

독립 설치 시에는 `skills/project-director` 폴더를 개인 스킬 경로에 두고 `$project-director`로 호출합니다. 같은 스킬을 중복 설치하지 않습니다. 감독 권한과 수락 기준은 해당 프로젝트에서 정합니다.

[동작 확인 사례](tests/scenarios.md) · [MIT](LICENSE)
