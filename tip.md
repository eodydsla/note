## SSH 오류 

PowerShell 또는 cmd에서 실행:

```powershell
ssh-keygen -R "[data04.kei.re.kr]:764"
```

- `-R` = Remove. `known_hosts`에 저장된 해당 호스트의 옛날 키를 삭제
- 포트가 22가 아니므로 `[호스트]:764` 대괄호 표기 필수 (생략하면 항목을 못 찾아 아무것도 안 지워짐)
- 실행 시 `known_hosts.old`로 백업된 뒤 해당 줄만 제거 → 재접속하면 새 지문 수락 프롬프트가 뜸
