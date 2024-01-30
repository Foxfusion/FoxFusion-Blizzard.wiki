FoxFusion.net  - Code Name: Blizzard

Link:
http://24.144.88.236/FoxFusion/Blizzard/www/index.php


FoxFusion - Code Name: “Blizzard”  - index.php

Index.php - is just a splash page. The index.php uses a navigation bar, the include statement  allows for navigation menu to be inserted into the page <?php include ‘Navigation/navbar.php ‘>.  In index.php has the file name, author, creation date, modified date, and description of the page. Next is the include statement for the Navbar. 
Next is the html lang  tag in eng for english. Next is the head  statement with meta tags . In the head tag is a link to Cascading Style Sheet (CSS). See  <link re=”stylesheet” type=”text/css” href=”CSS/style1.css”> - this will include the stylesheet to customize the look of the page. Set the title <title> FoxFusion</title> and then the end of the head statement. In the body  of the file there is a call out for the id associated within style1.css. Within the file style1.css  there is a statement called <header id=showcase”>. The header id is used in the index.php with include of the css file. The CSS File will display everything for the index.php file.  That is the last statement for the file. Then use the body and html close statements

Code For index.php

<?php


/* File Name: Foxfusion.net
    Create Date: 12/08/2023
   Modified Date: 12/11/2023
   Author: William Fox
   Description: Main Page  - for Foxfusion.net
*/


?>
<?php include 'Navigation/navbar.php' ?>




<html lang="en">
<head>


   <meta charset="UTF-8">
   <meta http-equiv="X-UA-Compatible" content="IE=edge">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <link rel="preconnect" href="https://fonts.gstatic.com">
   <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400&display=swap" rel="stylesheet">
   <link rel="stylesheet" type="text/css" href="CSS/style1.css">


   <title>FoxFusion</title>




</head>


<body>
<header id="showcase">




</body>
</html>


