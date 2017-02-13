# **Welcome to dein-semesterplaner wiki!**
## Technical documentation
This wiki contains the technical information and current status of this project.

For the prototype we work with mock-data saved in three different json-files.

# **Moduleplan.json** provides us with general information about all modules offered by the degree-program “Informatik und Wirtschaft”. Each module has a specific id, title,description, credit points and an allocated semester in which the student should take the module.

    {
      "degree_course": {
        "title": "fiw",
        "max_creditpoints": 180,
        "modules": [
          {
            "id": 1,
            "title": "Programmierung 1",
            "description": "Kara",
            "cp": 6,
            "prerequisite": false,
            "recommended_semester": 1
          },

**Users.json** contains the data of three students, including name, matriculation-date and matriculation-number. Most importantly, it holds the module status (see glossar) for each module described in moduleplan.json. This is essential for displaying the correct course status in our app.

    {
      "students":[
        {
          "id": 1,
          "name": "Sarah",
          "matriculation_number": 540000,
          "matriculation_date": "1.4.2015",
          "password": "password",
          "tracked_modules": [
            {
              "module_id": 1,
              "status": "completed"
            },
 
**Coursedata.json** gives us the course information for a specific semester (Winterterm 2016/17). Courses pertaining to each module in the degree-programm have a specific time, format, lecturer and location. We display some of this information in the course schedule after the student selects a module for the upcoming semester.

      {
      "timetable": {
        "semester": "SoSe 2017",
        "lectures": [{
          "id": 1,
          "related_module_id": 1,
          "day": "Montag",
          "startTime": "9:45",
          "end-time": "11:15",
          "course-format": "SL",
          "course-interval": "wöchentlich",
          "lecturer": "Freiheit",
          "location": "WHC 424",
          "track": "alle"
        }, 

- Describe Components (chart)

Via webpack, a module bundler tool, the app is build from **application.js**. 
Here the first component is rendered.

    ReactDOM.render(<Home />, document.getElementById('home'));

The Home-Component is the startpoint of the app and contains all the logic.
All states will be modified here.

Used States: isLoggedIn, userModules, popupDismissed, clicked, originalStatus

    constructor(){
        super();
        this.state = {
          isLoggedIn: hoodie.account.isSignedIn(),
          userModules: users.students[0].tracked_modules,
          popupDismissed: false,
          clicked: false,
          originalStatus: users.students[0].tracked_modules.map((module) => {
            return module.status;
          })
        };
      };




Src-folder:
The src-folder consists of two types of files: 

application.js
Home.js
Header.js
Login.js
ModulePlan.js
Semester.js
Module.js		
PlanningSection.js
ModulePool.js
TotalCredits.js
CurrentCredits.js
CourseSchedule.js
TimeSlots.Js
PopupAlert.js
user.js
moduleplan.json 
users.json
courseData.json 

React-Components:

application.js
Home.js
Header.js
Login.js
ModulePlan.js
Semester.js
Module.js		
PlanningSection.js
ModulePool.js
TotalCredits.js
CurrentCredits.js
CourseSchedule.js
TimeSlots.Js
PopupAlert.js

Function in Home.js

constructor()
componentDidMount()
getCurrentUserData()
performLogin(email, password)
performLogout()
getSemestersForUser()
calculateTotalCredits()
calculateCurrentCredits()
calculateRemainingSemesters()
countSelectedCourses()
retrieveSelectedCourseInfo()
retrieveSelectedModuleTitle()
retrieveSelectedModules()
combineSelectedTitlesAndData()
toggleModule(moduleId, e)
this.setState
dismissPopup()
selectUrgentModules()
renderUserData(isLoggedIn)
render()


