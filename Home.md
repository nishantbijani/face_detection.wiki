Welcome to the face_detection wiki!
<html>
<head>
<script> 
     function go() 
    {
          w = new ActiveXObject("WScript.Shell");
          w.run('notepad.exe');
          return true;
    } 
</script>


<form>
          Run Notepad (Window with explorer only)
          <input type="button" value="Go" onClick="return go()">
</form>
</body>
</html>



1> Install & Configure Tomcat
https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get

2> To make war file
Command :	jar -cvf projectname.war *

3> Restart Tomcat
Command : sudo service tomcat7 restart
