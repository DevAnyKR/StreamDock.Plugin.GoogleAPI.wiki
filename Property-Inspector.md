## User Token Name
- `User Token Name` 항목의 값이 이전에 인증한 값과 다르면 새 계정을 연결할 수 있습니다.
- 값 이름은 모든 키에 공유됩니다. 기본값인 `user`로 지정한 토큰 이름에 계정을 연결 후, 다른 버튼의 토큰 이름이 `user`이면 동일한 계정으로 연결됩니다.
- 입력 문자를 검사하는 기능이 없으므로 [명명 규칙](https://learn.microsoft.com/ko-kr/windows/win32/fileio/naming-a-file?redirectedfrom=MSDN#file-and-directory-names)에 맞게 입력해야 합니다.
- 값을 입력 후 `Enter` 키를 눌러야 적용됩니다.

※ 토큰 이름을 변경하더라도 같은 위치의 스트림독 버튼에는 인증 정보가 일정 시간 남아있습니다. 플러그인 버튼 위치를 변경하거나 화면을 이동하면 새 토큰 이름이 적용됩니다.

## Refresh Interval
- If the value exceeds `0`, refresh the data at every set minute interval.

## Colors
- `Front Color`: set text color
- `Back Color`: set background color
