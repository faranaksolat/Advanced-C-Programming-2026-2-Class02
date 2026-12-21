# Advanced C Programming and Practice
### 고급C프로그래밍및실습 · 2분반 / Section 2

**Sejong University | 세종대학교**  
Department of Artificial Intelligence and Data Science | 인공지능데이터사이언스학과  
**Fall 2026 (2026-2학기)**  
Instructor: **Prof. Faranak Solat**

---

## Git & GitHub: Zero to First Push

Git 및 GitHub의 기본 사용법을 학습하기 위한 수업용 실습 저장소입니다.  
A classroom demonstration for learning how to create a repository, track source code, and push a first commit.

### Lecture materials | 실습 자료

| Language | PDF |
| --- | --- |
| 한국어 · Korean | [Git & GitHub: 처음부터 첫 Push까지](docs/Git_GitHub_Zero_to_First_Push_Korean.pdf) |
| English · 영어 | [Git & GitHub: Zero to First Push](docs/Git_GitHub_Zero_to_First_Push_English.pdf) |

### Learning objectives | 학습 목표

1. GitHub 계정 및 저장소 생성 — Create a GitHub account and repository.
2. 로컬 Git 저장소 초기화 — Initialize a local Git repository.
3. 파일 변경 사항 관리 및 커밋 — Stage and commit changes.
4. 원격 저장소 연결 및 푸시 — Connect a remote repository and push.
5. 커밋 이력 확인 — Review commit history.

### Hands-on exercise | 실습 예제

Open [hello.c](examples/hello.c) in Visual Studio, build and run it, and then practice committing the source file to a repository of your own.

Visual Studio에서 예제 코드를 빌드 및 실행한 후, 본인의 GitHub 저장소에 커밋하고 푸시해 보세요.

```bash
git init
git add .
git commit -m "First C program"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

> Replace the example URL with your own repository URL. Never commit credentials, access tokens, personal information, or other sensitive data.  
> 예시 URL을 본인의 저장소 주소로 변경하세요. 비밀번호, 인증 토큰, 개인정보 등은 커밋하지 마세요.

### Course tools | 수업 활용 도구

| Tool | Use |
| --- | --- |
| Visual Studio & C | Weekly programming practice / 매주 프로그래밍 실습 |
| Online Judge (OJ) | In-class exercises and exams / 수업 실습 및 시험 |
| GitHub | Version control workshop / 버전 관리 실습 |
| Google Colab | Supplementary coding activities / 보조 코딩 실습 |

---

The original demonstration files are retained to preserve the classroom commit history.
기존 실습 파일 및 커밋 이력은 보존되어 있습니다.
