* Steps to set up project in Windows Visual Studio
  1. Install Community Edition of Visual Studio
  2. When installing Visual Studios, it will prompt you to install packages for Python
  3. Install Python 2.7
  4. Create Python Project
  5. Open Visual Studios 
  6. Open File > New > Project
  7. Click on Installed > Python 
  8. Select From Existing Python Code 
  9. Change Name to Boilerlist and click OK
  10. Select Boilerlist folder for existing code and click Next
  11. Select manage.py for choose which file to run when F5 is pressed and click Next
  12. Check Customize Project Type
  13. Select Django Web Project and click Finish
  14. Adding Virtual Environment(in Solution Explorer)
      * Right click Python Environment and click “Add Virtual Environment”
        * A requirement.txt should have been detected and already checked
        * If not detected, right click env and install requirement.txt after
      * Click Create
      * Note: expand Python Environment. If you have more than one environment, right click env and select `Activate Environment`.You now should be able to see a green triangle on the top left corner of the icon. If you only have one environment, do nothing.
  15. Right click PY Boilerlist
  16. Open Command Prompt Here
  17. If there is a change in the back end 

      Enter in `python manage.py makemigrations` 

      Enter in `python manage.py migrate`

  18. If there is a change in the front end 

      Enter in `python manage.py makemigrations main`

      Enter in `python manage.py migrate main`

  19. Close Command Prompt 
  19. Run Server
      Click on the Green trianble `> Web Server` to run in Windows Visual Studio
      
  
