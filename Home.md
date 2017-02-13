# **Welcome to dein-semesterplaner wiki!**
## Technical documentation
This wiki contains the technical information and current status of this project.

- Describe Components (chart)

Via webpack, a module bundler tool, the app is build from application.js. 
Here the first component is rendered.

    ReactDOM.render(<Home />, document.getElementById('home'));

The Home-Component is the startpoint of the app and contains all the logic and all states will be modified here.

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


