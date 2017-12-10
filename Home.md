# 학사정보관리시스템 페이지 만들기

***

## 프로그램 설명
- 스프링을 사용하여 학사정보 조회 및 수강신청 기능을 구현한 프로그램이다.

페이지는

1. 로그인 페이지
2. 학년/학기별 이수 총학점 조회 페이지
3. 이수 구분별 학점내역 페이지
4. 2018년도 1학기 수강 신청 페이지
5. 2018년도 1학기 수강 신청 조회 페이지

로 구성되어 있다.

***

## 코드 및 실행결과 설명
1. 필터를 이용하여 웹페이지 접속시 로그인을 확인하고 기존 DB에 등록되어 있을 경우 관리 시스템 메인 페이지로 접속 가능하다.

![로그인 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/login.PNG)

- 잘못된 사용자의 정보로 로그인 요청이 올 때에 에러 메세지를 나타내준다.
![잘못된 사용자 로그인 요청](https://github.com/ierahn/homework2/blob/master/homework2/images/wronglogin.PNG)
```
@Controller
public class LoginController {

	@RequestMapping("/login")
	public String shwLogin( @RequestParam(value="error", required=false) String error, 
			@RequestParam(value="logout", required=false) String logout, Model model) {
		if(error!=null) {
			model.addAttribute("errorMsg", "이름과 패스워드를 확인하십시오.");
		}
```

- 로그인 성공 후 메인 페이지가 나타나고 총 네 가지 항목이 나온다.
![메인 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/homepage.PNG)
- 로그아웃 버튼을 누르게 되면 로그아웃 확인 메세지와 로그인 페이지가 뜨게 된다.
![로그아웃 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/logout.PNG)
***

2. 학년/학기별 이수 총학점
![학년/학기별 이수 총학점](https://github.com/ierahn/homework2/blob/master/homework2/images/1.PNG)
```
public List<CourseDB> sortBySemester() {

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
	}
```

- CourseDAO 클래스 내에 구현되어 있고 sql문 쿼리를 통해 수강년도와 학기별 이수 총학점을 불러온 것을 볼 수 있다.

- 링크를 누르게 되면 해당년도와 학기에 수강했던 과목들에 대한 정보가 나오게 된다. 
![링크 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/1-1.PNG)
- Coursecontroller 내에서 구현된 showSubjectList 에서 볼 수 있듯이 jsp에서 URL로 넘겨준 해당년도와 학기를 받아와서 변수로 저장하였다.

```
@RequestMapping(value = "/mycourse", method = RequestMethod.GET)
	public String showSubjectList(HttpServletRequest httpServletRequest, Model model) {
		String year = httpServletRequest.getParameter("year");
		int yearInteger = Integer.parseInt(year);
		String semester = httpServletRequest.getParameter("semester");
		int semesterInteger = Integer.parseInt(semester);
		
		System.out.println(yearInteger);
		System.out.println(semesterInteger);
		
		List<CourseDB> mycourse = courseService.mycourse(yearInteger, semesterInteger);
		model.addAttribute("mycourse", mycourse);
		
		return "mycourse";
	}
```

- 받아온 년도와 학기 파라미터 값들은  CourseDAO 클래스 내에 mycourse 안에서 sql문의 where절로 들어가 링크를 누를 때마다 해당년도와 학기에 따른 수강목록들이 나오게 된다.

```
public List<CourseDB> mycourse(int year, int semester) {
		
		String sqlStatement = "select * from mydb where year=? and semester=?";
		return jdbcTemplate.query(sqlStatement, new Object[] {year, semester}, new RowMapper<CourseDB>() {
			public CourseDB mapRow(ResultSet rs, int rowNum) throws SQLException {

				CourseDB subject = new CourseDB();

				subject.setYear(rs.getInt("year"));
				subject.setSemester(rs.getInt("semester"));
				subject.setCode(rs.getString("code"));
				subject.setName(rs.getString("name"));
				subject.setCategory(rs.getString("category"));
				subject.setCredits(rs.getInt("credits"));

				return subject;

			}

		});
	}
```
***
- 두번째 이수 구분별 학점내역을 클릭하면 내가 수강하였던 과목들의 구분별 총 학점이 나오게 된다.
![이수 구분별 학점내역 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/2.PNG)
- CourseDAO 클래스 내 sortByCategory 메서드에서 sql문 쿼리를 통해 총학점에 대한 필드를 학점 레코드 안에 포함시켜 받아왔다.

```
public List<CourseDB> sortByCategory() {
		String sqlStatement = "select ifnull(category,'총학점') category, sum(credits) as credits from mydb group by category with rollup";

		return jdbcTemplate.query(sqlStatement, new RowMapper<CourseDB>() {
			public CourseDB mapRow(ResultSet rs, int rowNum) throws SQLException {

				CourseDB subject = new CourseDB();

				subject.setCategory(rs.getString("category"));
				subject.setCredits(rs.getInt("credits"));

				return subject;

			}

		});
	}
```
***
3. 수강 신청을 누르게 되면 수강하고 싶은 강의에 대해 등록하는 form이 나오고 수강신청을 누르게 되면 이 내용이 DB에 저장된다.
![수강 신청 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/3-1.PNG)

![수강 신청 완료 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/3-2.PNG)

- 이는 DB에 저장 된다.
![수강 신청 내역 DB내 확인](https://github.com/ierahn/homework2/blob/master/homework2/images/3db.PNG)
***
4. 수강 신청 조회를 누르게 되면 수강 신청을 한 과목만 나타나게 된다.
![수강 신청 조회 페이지](https://github.com/ierahn/homework2/blob/master/homework2/images/4.PNG)
```
public List<CourseDB> getNewRegistration() {
		
		String sqlStatement = "select * from mydb where year=2018";
		return jdbcTemplate.query(sqlStatement, new RowMapper<CourseDB>() {
			public CourseDB mapRow(ResultSet rs, int rowNum) throws SQLException {

				CourseDB subject = new CourseDB();

				subject.setYear(rs.getInt("year"));
				subject.setSemester(rs.getInt("semester"));
				subject.setCode(rs.getString("code"));
				subject.setName(rs.getString("name"));
				subject.setCategory(rs.getString("category"));
				subject.setCredits(rs.getInt("credits"));

				return subject;

			}

		});
	}
```