# **Style Sheet for index.php - Style1.css**
File under the path CSS/style1.css - The file style1.css contains a splash image for index.php.
The showcase tag contains the  splash image. 
### Style1.css contains the following:
**Margin** is set to 0
P**adding **is set to 0
**Body** contains font of Arial and size of 17  and background of FFFFF which is white 
**Showcase Parameter** contains the image URL point to the image with the image centered, height of 100 vh, setup Flex to allow the image to adjust to resolution and size of browser, justify content is set to center and padding is set to 0 20 px
**Showcase h1 Parameter** has a font size set to 50 px   

 
File Name: style.css
Create Date: 12/06/2023
Modified Date: 12/11/2023
Author: William Fox
Description: CSS Page for Foxfusion.net - Style


*{
   margin:0;
   padding:0;
}


body {
   margin:0;
   font-family: Arial, Helvetica, sans-serif;
   color: #ffffff;
   font-size: 17px;
   line-height: 1.5;
}






#showcase{
   background-image:url('../Images/Home/ML5.png');
   background-size:cover;
   background-position: center;
   height:100vh;
   display:flex;
   flex-direction:column;
   justify-content:center;
   align-items:center;
   text-align: center;
   padding: 0 20px;
}




#showcase h1{
   font-size: 50px;
   line-height:1.2;
}
