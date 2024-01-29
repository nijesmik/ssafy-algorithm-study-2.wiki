# 🤝 Convention

## 1. 폴더 및 파일 구조

   1. 각자 본인의 `username`에 해당하는 폴더를 생성합니다. 이 폴더 안에서 자신의 모든 파일을 관리합니다.

   2. 매주 제출할 파일들을 `week` 폴더 안에 담아 제출합니다.

   3. 파일 이름은 자유롭게 하셔도 좋습니다.

   - 예시

     ```
     .
     ├── user-name-1
     │   ├── week01
     │   │   ├── 1012.java
     │   │   └── 6603.java
     │   └── week02
     │       ├── 후보키.java
     │       ├── 팰린드롬.java
     │       └── 아기상어.java
     └── user-name-2
         ├── week01
         │   ├── 탑.java
         │   └── 괄호의_값.java
         └── week02
             ├── 아기_상어.java
             ├── 후보키
             │   └── Solution.java
             └── 팰린드롬.java
     ```

## 2. Commit

   ```
   <tag>(<week>): <problem_name>
   ```

   1. 문제마다 하나씩 커밋 (문제 한꺼번에 커밋 금지)

   2. 영어는 모두 소문자로 작성

   3. tag

      |             | 설명                               |
      | ----------- | --------------------------------- |
      | ✨ feat     | 문제 제출                            |
      | 🔨 fix      | 틀린 문제 수정                        |
      | ♻️ refactor  | 맞은 문제 리팩토링                     |
      | 🎨 style    | formatting, missing semi colons, … |
      | 📝 docs     | documentation                      |
      | 🚚 chore    | move or rename resources, maintain |
      | 🔀 merge    | merge                              |

## 3. PR

   ```
   [<week>] <user_name> PR
   ```
