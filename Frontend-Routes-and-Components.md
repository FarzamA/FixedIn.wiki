# Routes and Components
* `Root`
    * `App`
    * `TopNav` 
    * `Main Component`
### Not Logged In
* `/`
    * `Splash`
* `/login`
    * `Login Form`
* `/signup`
    * `SignUp`
        * `EmailForm`
        * `/signup/name`
        * `/signup/location` 
        * `/signup/job` 

### Logged In
* `/feed`
    * `LeftNav` 
        * `Image`
        * `CurrentUserInfo`
        * `Connections`
    * `Feed`
        * `Posts`
            * `Comments`
            * `Likes`
    * `RightNav`
        * `News`
* `/users/:id` 
    * `Profile`
        * `User`
            * `UserInfo`
            * `ExperienceIndex`
              * `Experience`
            * `EducationIndex`
              * `Education`
            * `SuggestedConnectionsIndex`
              * `SuggestedConnection`
* `/network`
    * `Network`
        * `ConnectionsSideBar`
            * `Connection`
        * `RequestsIndex`
            * `Request`
        * `SuggestedConnectionsIndex`
            * `SuggestedConnection`
* `/network/connections`
    * `Connections`
        * `ConnectionsIndex`
            * `Connection` 
### Modals 
* Edit Profile
* Add Experience
* Add Education
* Create Post



