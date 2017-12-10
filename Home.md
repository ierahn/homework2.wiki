# 2017년 2학기 웹프레임워크1 과제2 학사정보관리시스템 페이지 만들기

***

## 프로그램 설명
- 스프링을 사용하여 학사정보 조회 및 수강신청 기능을 구현한 프로그램이다. 페이지로는 로그인 페이지, 학기별 이수 학점 조회 페이지, 이수 구분별 학점 조회 페이지, 수강 신청하기 페이지, 수강 신청 조회 페이지로 구성되어 있다.

***

## 코드 및 실행결과 설명
- 웹페이지 접속시 인증 유무를 체크하여 기존 DB에 등록되어 있을 경우 관리 시스템 메인 페이지로 접속 가능하다.

` 
@Controller
public class LoginController {

	@RequestMapping("/login")
	public String shwLogin( @RequestParam(value="error", required=false) String error, 
			@RequestParam(value="logout", required=false) String logout, Model model) {
		if(error!=null) {
			model.addAttribute("errorMsg", "이름과 패스워드를 확인하십시오.");
		}`
실행결과
