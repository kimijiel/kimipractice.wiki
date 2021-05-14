## Java 프로젝트 파일 생성
* jdk 와 eclipse 다운로드
* Project file 생성 : Ctrl + N  > java project 입력 후 생성
* **대소문자 꼭 구분할 것!**<br/>

## Hello World
> 예시
```
public class HelloWorld {
	public static void main(String[] args) {
		System.out.println("Hi World");
		System.out.println("Hi javaKimi");
		System.out.println("Hi Ezekiel");
	}
}
```

## Github 저장소 생성 및 markdown 문법 사용 (wiki 문서)
* 계정 생성
* markdown 문법<br/>
: ##     - 제목<br/>
: **   ** - 글자 굵게<br/>
: 꺽인 괄호 br/ 꺽인 괄호 - 다음문장으로 이동<br/>
: *       - 작은 기호<br/>
: 숫자'1' 왼쪽 기호 3개 반복 - 코드 칸 입력<br/>
: >      - 앞머리 박스만들기 (인용)<br/>

## Github 저장소 와 이클립스 연결 
* 프로젝트 파일 우클릭 > team > share project 
* use or create reopitory ~~ 체크하면 아래 박스에 선택할 수 있는게 생김 > 선택
* URL 자동생성되며 왼쪽에 있는 create repository 클릭 >> 이클립스 내에 github 저장소가 생기는 것임 
* 프로젝트 우클릭 > team > add to index 클릭
* 프로젝트 우클릭 > team > commit >> 이클립스 저장소에 있는 모든 코드들이 로컬 저장소에 저장되는 것! 
* **Commit** 이클립스에 만들어 놓았던 코드들의 변경된 내용을 로컬 저장소에 반영하는것

## 로컬에 저장해놓은 소스코드를 github 저장소에 올리는 방법<br/>
* 프로젝트 우클릭 > team > push branch 'master' 클릭
* github 저장소 url을 입력한 후 아래 ID, PW 입력 후 Next, Next, finish
* github 저장소의 code 클릭 > src폴더 안에 코드 있음 
* 이클립스에서 코드를 변경하고 저장하면 git staging 화면의 unstaged changes 부분에 변경내용이 생김
* 위 변경내용을 staged changes로 드래그 앤 드랍 
* 우측하단 commit and push 클릭하면 로컬 저장소에도 변경 내용 반영하면서 github 자동으로 추가됨 
* 이클립스에서 github staging 보려면 window - show view - others 에서 github 검색하고 열 수 있음

 
