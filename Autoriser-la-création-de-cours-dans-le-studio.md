La demande apparait normalement à l'adresse  /admin/course_creators/coursecreator/ après avoir fait une demande de création de cours dans le studio.  

**_Pas encore fonctionnel sur koa-prod (mais OK sur koa-qualif) _** 

Possibilité de contourner en BDD :  

`sudo mysql`   
`use edxapp;`   
`SELECT * FROM auth_user WHERE username = 'testStudio';`   
noter l'id, exemple : 1073 ici  
`SELECT * FROM course_creators_coursecreator;`  
`UPDATE course_creators_coursecreator SET state = 'granted' WHERE user_id = 1073;`  