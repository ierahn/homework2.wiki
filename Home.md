# 2017년 2학기 웹프레임워크1 과제2 학사정보관리시스템 페이지 만들기

***

## 프로그램 설명
- 스프링을 사용하여 학사정보 조회 및 수강신청 기능을 구현한 프로그램이다.

페이지로는 

* 로그인 페이지
*학년/학기별 이수 총학점 조회 페이지
*이수 구분별 학점내역 페이지
*2018년도 1학기 수강 신청 페이지
*2018년도 1학기 수강 신청 조회 페이지

로 구성되어 있다.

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
- 로그인 성공 후 메인 페이지가 나타나고 총 네 가지 항목이 나온다.

- 학년/학기별 이수 총학점

`public List<CourseDB> sortBySemester() {

		String sqlStatement = "select year, semester, sum(credits) as credits from mydb group by semester, year order by year, semester";

		return jdbcTemplate.query(sqlStatement, new RowMapper<CourseDB>() {
			public CourseDB mapRow(ResultSet rs, int rowNum) throws SQLException {

				CourseDB subject = new CourseDB();

				subject.setYear(rs.getInt("year"));
				subject.setSemester(rs.getInt("semester"));
				subject.setCredits(rs.getInt("credits"));

				return subject;

			}

		});
	}`

CourseDAO 클래스 내에 구현되어 있는데  sql문 쿼리를 통해 수강년도와 학기별 이수 총학점을 불러왔다.
