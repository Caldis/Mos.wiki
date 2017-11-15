# Conflict
- Please do not use SmoothScroll or any other applications that will handle the mouse wheel
- If you are using a Logitech series of mice, please disable the mouse's smooth scrolling function in Logitech Options
- if your browser uses a smooth rolling related applications, there will be conflicts, disable the corresponding plug-in can be resolved
- If you are browsing the page embedded in the smooth rolling of the relevant plug-in, will conflict with the Mos, in serious cases will cause rolling response hysteresis or page rolling cardton
- If you are using SteerMouse, you may have some unexpected problems, such as triggering unpredictable scaling in the Microsoft Office family of applications, update your SteerMouse may fix this problem. (@YaoZhongtian https://github.com/Caldis/Mos/issues/37)

# Failure
- if invalid in an application, check whether the application is still in the whitelist mode and still remain in the exception list, or disable the application's scrolling in the exception list. If it is still invalid, please send a question.
- Mos can not distinguish between the black apple under the touchpad and mouse scroll, because the black Apple's touchpad drive is actually a simulated ordinary mouse (also can not use touch gestures), in other words, whether the mouse or touchpad Of the rolling events, will be smooth through the Mos, can not flip alone rolling

# Exception
- If you try to add a Steam application to an exception list, you will sometimes find it not being added to the list normally because the Steam application is actually installed on
`/Users/[your-username]/Library/Application Support/Steam/steamapps/common` directory under the directory, and the Application directory is just a shortcut. If you want to add a Steam application to the exception list, Above the path to find the corresponding application to add, or go to your own set of the folder path to add the corresponding application
- In some applications that roll in single-screen units (PDF reader, or page application), scrolling once may cause scrolling multiple pages because Mos splits a single scroll into multiple small scrolling to smooth And you can try to add the application in the exception list and then disable its smooth scrolling function; or scroll within the corresponding application with reference to its settings. Mode is set to normal scrolling instead of page scrolling