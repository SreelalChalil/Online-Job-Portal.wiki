## Form Validation Method:

In this project a combination of Php & AJAX script is used for validating the HTML form inputs.   
Visit w3schools to learn more about AJAX (http://www.w3schools.com/ajax/).   
Forms elements that require no text validation is given the HTML5 attribute "required" so that such elements cant be empty.  

The AJAX script is located at **js/validate.js**   
 
`function validate(type,field, query) {`    
`var xmlhttp;`    
`if (window.XMLHttpRequest) { // for IE7+, Firefox, Chrome, Opera, Safari`        
`xmlhttp = new XMLHttpRequest();`      
`} else { // for IE6, IE5`       
`xmlhttp = new ActiveXObject("Microsoft.XMLHTTP");`           
`}`      
`xmlhttp.onreadystatechange = function() {`        
`if (xmlhttp.readyState != 4 && xmlhttp.status == 200) {`           
`document.getElementById(field).innerHTML = "Validating..";`        
`} else if (xmlhttp.readyState == 4 && xmlhttp.status == 200) {`        
`document.getElementById(field).innerHTML = xmlhttp.responseText;`       
`} else {`        
`document.getElementById(field).innerHTML = "Error Occurred. <a href='index.php'>Reload Or Try Again</a> the page.";`  
`}`       
`}`          
`xmlhttp.open("GET", "/job_portal/js/valid.php?type=" + type + "&query=" + query, true);`        
`xmlhttp.send();`        
`}`       
`      

A small snippet from **valid.php** file  in "js" directory is given below:

`include_once('config.php');`    
`$value = $_GET['query'];`     
`$formfield = $_GET['type']; // type of validation to do`         
`// Check Valid or Invalid user name when user enters user name in username input field.`  
`if ($formfield == "username") {`   
	` if($value=="")`      
    `echo "Name Cant be empty";`  
 `else if (strlen($value) < 3) {`      
`echo "Must be 3+ letters";`      
`} `       
`}`      
`