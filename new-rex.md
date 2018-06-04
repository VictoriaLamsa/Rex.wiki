<?php
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

/*
Tested working with PHP5.4 and above (including PHP 7 )

 */
require_once './vendor/autoload.php';

use FormGuide\Handlx\FormHandler;


$pp = new FormHandler();

$validator = $pp->getValidator();
$validator->fields(['name','email'])->areRequired()->maxLength(50);
$validator->field('email')->isEmail();
$validator->field('message')->row="5";




$pp->sendEmailTo('victoria.lamsa@gmail.com'); // ← Your email here

echo $pp->process($_POST);

?>


<!DOCTYPE html>
<html lang="en">
<head>
  <!-- -->
  <title>Rex Center</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
  <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet" type="text/css">
  <link href="https://fonts.googleapis.com/css?family=Lato" rel="stylesheet" type="text/css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
  <style>
  body {
      font: 400 15px Lato, sans-serif;
      line-height: 1.8;
      color: #818181;
  }
  h2 {
      font-size: 24px;
      text-transform: uppercase;
      color: #303030;
      font-weight: 600;
      margin-bottom: 30px;
  }
  h4 {
      font-size: 19px;
      line-height: 1.375em;
      color: #303030;
      font-weight: 400;
      margin-bottom: 30px;
  }  
  .jumbotron {
	  height:120px;
      background-color: #3fcad8;
      color: #fff;
      padding: 100px 25px;
      font-family: Montserrat, sans-serif;
  }
  
  #newclientimage {
	  padding-bottom:1px;
  }
  
  #jumbotronText h2 {
	  color:white;
	  
  }
  
  #front {
	  padding:0;
	  margin:25px 0 0 0;
	 

  }
  
  
  #mbocalendar{
	  margin:-40px 0 0 0;
	  padding:0;
	  
  }
  
  .container-fluid {
      padding: 60px 50px;
  }
  .bg-grey {
      background-color: #f6f6f6;
  }
  .logo-small {
      color: #f4511e;
      font-size: 50px;
  }
  .logo {
      color: #f4511e;
      font-size: 200px;
  }
  .thumbnail {
      padding: 0 0 15px 0;
      border: none;
      border-radius: 0;
  }
  .thumbnail img {
      width: 100%;
      height: 100%;
      margin-bottom: 10px;
  }
  .carousel-control.right, .carousel-control.left {
      background-image: none;
      color: #f4511e;
  }
  .carousel-indicators li {
      border-color: #f4511e;
  }
  .carousel-indicators li.active {
      background-color: #f4511e;
  }
  .item h4 {
      font-size: 19px;
      line-height: 1.375em;
      font-weight: 400;
      font-style: italic;
      margin: 70px 0;
  }
  .item span {
      font-style: normal;
  }
  .panel {
      border: 1px solid #3fcad8; 
      border-radius:0 !important;
      transition: box-shadow 0.5s;
  }
  .panel:hover {
      box-shadow: 5px 0px 40px rgba(0,0,0, .2);
  }
  .panel-footer .btn:hover {
      border: 1px solid #3fcad8;
      background-color: #fff !important;
      color: #3fcad8;
  }
  .panel-heading {
      color: #fff !important;
      background-color: #3fcad8 !important;
      padding: 25px;
      border-bottom: 1px solid transparent;
      border-top-left-radius: 0px;
      border-top-right-radius: 0px;
      border-bottom-left-radius: 0px;
      border-bottom-right-radius: 0px;
  }
  .panel-footer {
      background-color: white !important;
  }
  .panel-footer h3 {
      font-size: 32px;
  }
  .panel-footer h4 {
      color: #aaa;
      font-size: 14px;
  }
  .panel-footer .btn {
      margin: 15px 0;
      background-color: #3fcad8;
      color: #fff;
  }
  .navbar {
	  
      margin-bottom: 0;
      background-color: #003d60;
      z-index: 9999;
      border: 0;
      font-size: 12px !important;
      line-height: 1.42857143 !important;
      letter-spacing: 4px;
      border-radius: 0;
      font-family: Montserrat, sans-serif;

  }
  
  .navbar-brand {
	  margin:3px 0 0 0;
	  padding:0;
	  
	
  }
  .navbar li a, .navbar .navbar-brand {
      color: #fff !important;
  }
  .navbar-nav li a:hover, .navbar-nav li.active a {
      color: #ff5300 !important;
      background-color: #fff !important;
  }
  .navbar-default .navbar-toggle {
      border-color: transparent;
      color: #fff !important;
  }
  
  
  footer .glyphicon {
      font-size: 20px;
      margin-bottom: 20px;
      color: #f4511e;
  }
  .slideanim {visibility:hidden;}
  .slide {
      animation-name: slide;
      -webkit-animation-name: slide;
      animation-duration: 1s;
      -webkit-animation-duration: 1s;
      visibility: visible;
  }
  @keyframes slide {
    0% {
      opacity: 0;
      transform: translateY(70%);
    } 
    100% {
      opacity: 1;
      transform: translateY(0%);
    }
  }
  @-webkit-keyframes slide {
    0% {
      opacity: 0;
      -webkit-transform: translateY(70%);
    } 
    100% {
      opacity: 1;
      -webkit-transform: translateY(0%);
    }
  }
  @media screen and (max-width: 768px) {
    .col-sm-4 {
      text-align: center;
      margin: 25px 0;
    }
    .btn-lg {
        width: 100%;
        margin-bottom: 35px;
    }
  }
  @media screen and (max-width: 480px) {
    .logo {
        font-size: 150px;
    }
  }
  </style>
</head>
<body id="myPage" data-spy="scroll" data-target=".navbar" data-offset="60">

<nav class="navbar navbar-default navbar-fixed-top">
  <div class="container">
	  
<?php

<!--
	$emailTo="";
	$subject="";
	$body=";
	$headers="";

	if (mail($emailTo, $subject, $body, $headers)) {
echo "Thank you for your email! We will get back to you shortly";

} else {
	
	echo "Mail not sent, please try again.";
}


-->

?>
    <div class="navbar-header">
      <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>                        
      </button>
      <a class="navbar-brand" href=""><img src="images/Rexlogo.png"></a>
    </div>
    <div class="collapse navbar-collapse" id="myNavbar">
      <ul class="nav navbar-nav navbar-right">
        <li><a href="#services">SERVICES</a></li>
		  
        <li><a href="#newclients">NEW CLIENTS</a></li>
        <li><a href="#book">BOOK A SWIM</a></li>
        <li><a href="#pricing">PRICING</a></li>
        <li><a href="#contact">CONTACT</a></li>
      </ul>
    </div>
  </div>
</nav>

<div class="jumbotron text-center">
	
<div id="jumbotronText">
  <h2>Canine Aquatic Services</h2> 
  <p></p> 
</div>
</div>

<!-- Container (About Section) -->
<div id="services" class="container-fluid">
  <div class="row">
    <div class="col-sm-8">
      <h2>Welcome to the Rex Center!</h2></br>
      <h4>Dogs of all ages and physical conditions benefit from exercise and bodywork in our warm water pool. Warm water swimming is low-impact, restorative, and gentle-yet-conditioning. It is a wonderful way to help your pup to recover after injuries, surgeries or to provide a soothing experience for your senior. We also provide a happy and safe environment for the first time swimmers. Our swim coaches will encourage them to become confident and strong swimmers while having a great time! </br></br>All of our swims are private sessions and by appointment only, and have a 24h cancellation policy.</br></br>If your dog has a specific medical condition we recommend that you consult with your veterinarian before booking the swim. If you are looking for a veterinary evaluation, orthopedic braces, water treadmill or physical rehabilitation exercises, please contact 
		  
		 <a href="http://www.awelladjustedpet.com"> <button type="button" class="btn btn-light">A Well Adjusted Pet</button></a>.
</h4>
     
      
    </div>
<div id="front">
    <div class="col-sm-4">
      <img src="images/welcomeimage.jpg">
    </div>
  </div>
</div>
</div>

	  
	  
	  <div id="services" class="container-fluid text-center bg-grey">
	    
	    <h2>What we offer</h2>
	    <br>
				
	    <div class="row slideanim">
			
	             <div class="col-lg-4">
               <img src="images/mobilityimage.jpg" style="img-circle">
	             
	               <h2>Mobility concerns</h2>
	               <p> Swimming is a low-impact, non-weightbearing exercise that can be greatly beneficial for arthritis and dysplasia or to aid with neurological and post-orthopedic procedures. Your pup will receive bodywork in the warm pool which can speed up the recovery.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/seniorsimage.jpg" style="img-circle">
	               <h2>Seniors</h2>
	               <p>Swimming can improve cardiovascular health while toning and strengthening the muscles. It promotes full range-of-motion and blood circulation. Your pup will receive bodywork, floating and streching in the pool. All this can help with stiffness, joint pain, appetite, good night sleep and spirit.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/learnimage.jpg" style="img-circle">
	               <h2>Learn to swim</h2>
	               <p>Our warm water pool and skilled swim coaches can help your pup to learn to swim and be comfortable and confident in the water. Some pups are natural swimmers while others may need more practice. We have lot's of toys and treats and our competent coaches have lot's of exprience in working with all ages and breeds.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/exerciseimage.jpg" style="img-circle">
	               <h2>Exercise</h2>
	               <p>Swimming is a safe and joint-friendly exercise for giant breeds and growing puppies. Overweight pups will benefit from non-weightbearing exercise and a faster metabolism. Swimming is one of the best cardio workouts for performance pups interested in wide variety of dog sports.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/advancedimage.jpg" style="img-circle">
	               <h2>Advanced swims</h2>
	               <p>Our Advanced swims are for the pups that are motivated to enjoy the pool without a coach guidance. Your pup has to attend a New Client Swim and be approved by our swim coaches before you can book an advanced swim.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/multipleimage.jpg" style="img-circle">
	               <h2>Multiple dog swims</h2>
	               <p>We offer multiple dogs swims for the pups from the same household. Please talk to our swim coaches to see if your dogs are a good fit for this.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	           </div><!-- /.row -->
</div>
		
	   
	  
	  
<div id="newclients" class="container-fluid">
  <div class="row">
	  
    <div class="col-sm-8">
      <h2>New Clients</h2><br>
	  <h4>Our "New Client Swim" is a 45min private session with your own swim coach that will be guiding and supporting your pup at all times. After a quick intake in the lobby, you will proceed to our warm water indoor pool where a swim coach will gently introduce your pup to the pool. Depending on the individual needs of your pup, the swim coach will focus on mobility, bodywork, swimming techinque, confidence, exercise, relaxation and toy or treat play. You will be actively present during the swim cheering and engaging  your pup from the pool side. We have plenty of toys, treats, floating aids and towels at the pool. You are welcome to bring your pups favorite toys and treats.
	  </br></br> <!--  Please fill out our new client form, then -->Please book a "New Client Swim" session through our secured MBO software. If you prefer, you can also contact us directly at <strong> info@therexcenter.com </strong>.</br></br> All of our swims have a 24h cancellation policy. If you don't receive an email confirmation after booking, please contact us to verify that your swim is scheduled.</h4></br>
	  
	<!--  <button type="button" class="btn btn-success">NEW CLIENT FORM</button>
	  -->
	  
  </div>
  
	  <div id="newclientimage">
	      <div class="col-sm-4">
	  <img src="images/newclientimage1.jpg">
  </div></br>
	      <div class="col-sm-4">
	  <img src="images/newclientimage2.jpg">
  </div>
</div>


  </div>
 </div>
</div>

	  <div id="book" class="container-fluid bg-grey">
	    <div class="row">
	      <div class="col-sm-4">
  
	      </div>
	     
		  <div class="col-sm-8">
	        <h2>BOOK A SWIM</h2><br>
	<div id="mbocalendar">  
	  <script>
	    healcode_widget_id = "9b10815792b";
	    healcode_widget_name = "appointments";
	    healcode_widget_type = "mb";
	    document.write(unescape("%3Cscript src='https://widgets.healcode.com/javascripts/hc_widget.js' type='text/javascript'%3E%3C/script%3E"));
	    // Healcode Appointment Widget for The Rex Center : Appointments
	  </script>
	  <noscript>Please enable Javascript in order to get <a href="https://manager.healcode.com" target="_blank">HealCode</a> functionality</noscript>
	  <br/>
	  <h4>Or use our <a href="https://clients.mindbodyonline.com/ASP/adm/adm_appt_search.asp?studioid=9656&view=&sSU=&qParam=&lvl=&catid=&prodid=&date=5%2F31%2F2018&classid=0&trn=0&loc=1&stype=%2D9&prodGroupId=&vt=&justloggedin=&pMode=0&tg=&optForwardingLink=&nLgIn=&page="> Mind Body Website </a> to log in and book a swim.
  </div>
  
    </div>
  </div>
</div>






<!-- Container (Pricing Section) -->
<div id="pricing" class="container-fluid">
  <div class="text-center">
    <h2>Pricing</h2>
  </div>
  <div class="row slideanim">
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>New Client Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>45min</strong> </p>
          <p><strong>Private session</strong></p>
          <p><strong>Swim coach</strong></p>
          <p><strong>Everything included</strong></p>s
		  
        </div>
        <div class="panel-footer">
          <h3>$69</h3>
          <h4>If you have 2 dogs under 20lbs both dogs can be included in the swim for additional $20 </h4>
        </div>
      </div>      
    </div>     
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>Assisted Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>25min or 50min</strong></p>
          <p><strong>Private session</strong></p>
          <p><strong>Swim coach</strong></p>
          <p><strong>Everything included</strong></p>
		  
          
          <p></p>
          <p>Please see MBO for 2 dog pricing or contact us for assistance.</p>
        </div>
        <div class="panel-footer">
          <h3>$57 / 25min</h3>
          <h3>Summer Special! Learn to swim $150 for 3 sessions</h3>
          <h4>We also have other package options available!</h4>
		  <h3>$99 / 50min</h3>
		  <h4>Discounted price of $267 for 3 sessions</h4>
           
        </div>
      </div>      
    </div>       
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>Advanced Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>25min or 50min</strong> </p>
          <p><strong>Private session</strong> </p>
          <p><strong>No swim coach</strong> </p>
          <p><strong>Bring your own towels</strong></p>
          <p>You must be approved for Advanced swims before booking this session.</p>
          <p>Please see MBO for 2 dog pricing or contact us for assistance.</p>
		  
        </div>
        <div class="panel-footer">
          <h3>$37 / 25min</h3>
          <h4>Discounted price of $99 for 3 sessions</br>
		  We also have other package options available!</h4>
          <h3>$65/ 50min</h3>
          <h4>Discounted price of $189 for 3 sessions</h4>
        </div>
      </div>      
    </div>    
  </div>
</div>

<!-- Container (Contact Section) -->
<div id="contact" class="container-fluid bg-grey">
  <h2 class="text-center">CONTACT</h2>
  <div class="row">
    <div class="col-sm-5">
			<h4>If you are looking for a veterinary evaluation, orthopedic braces or water treadmill and physical exercise services, please contact <a href="http://www.awelladjustedpet.com"> A Well Adjusted Pet</br> (415)967-3861</br> info@awelladjustedpet.com</a></h4>
		
      <p>Contact us and we'll get back to you shortly.</p>
      <p><a href="https://goo.gl/maps/4cvux1my18E2"><span class="glyphicon glyphicon-map-marker"></span> 1040 Palmetto Avenue, Pacifica, CA 94044</a></p>
      <p><span class="glyphicon glyphicon-phone"></span> (415)578-5735</p>
      <p><span class="glyphicon glyphicon-envelope"></span> info@therexcenter.com</p>
    </div>
    <div class="col-sm-7 slideanim">
		
		<div class="row">
		    <div class="col-md-6 " id="form_container">
				
		        <form role="form" method="post" id="reused_form">

		            <div class="row">
		                <div class="col-sm-12 form-group">
		                    <label for="message">
		                        Message:</label>
		                    <textarea class="form-control" type="textarea" id="message" name="message" maxlength="6000" rows="7"></textarea>
		                </div>
		            </div>
		            <div class="row">
		                <div class="col-sm-6 form-group">
		                    <label for="name">
		                        Your Name:</label>
		                    <input type="text" class="form-control" id="name" name="name" required>
		                </div>
		                <div class="col-sm-6 form-group">
		                    <label for="email">
		                        Email:</label>
		                    <input type="email" class="form-control" id="email" name="email" required>
		                </div>
		            </div>



		            <div class="row">
		                <div class="col-sm-12 form-group">
		                    <button type="submit" class="btn btn-lg btn-default pull-right" >Send →</button>
		                </div>
		            </div>

		        </form>
		        <div id="success_message" style="width:100%; height:100%; display:none; ">
		            <h3>Posted your message successfully!</h3>
		        </div>
		        <div id="error_message"
		                style="width:100%; height:100%; display:none; ">
		                    <h3>Error</h3>
		                    Sorry there was an error sending your form.

		        </div>
		    </div>
		</div>

<!-- Add Google Maps -->
<!--
<div id="googleMap" style="height:400px;width:100%;"></div>
<script>
function myMap() {
var myCenter = new google.maps.LatLng(41.878114, -87.629798);
var mapProp = {center:myCenter, zoom:12, scrollwheel:false, draggable:false, mapTypeId:google.maps.MapTypeId.ROADMAP};
var map = new google.maps.Map(document.getElementById("googleMap"),mapProp);
var marker = new google.maps.Marker({position:myCenter});
marker.setMap(map);
}
</script>
<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBu-916DdpKAjTmJNIgngS6HL_kDIKU0aU&callback=myMap"></script>
-->
<!--
To use this code on your website, get a free API key from Google.
-->

<footer class="container-fluid text-center">
  <a href="#myPage" title="To Top">
    <span class="glyphicon glyphicon-chevron-up" style="color:#1294ac"></span>
  </a>
  <p>The Rex Center</p>
</footer>

<script>
$(document).ready(function(){
  // Add smooth scrolling to all links in navbar + footer link
  $(".navbar a, footer a[href='#myPage']").on('click', function(event) {
    // Make sure this.hash has a value before overriding default behavior
    if (this.hash !== "") {
      // Prevent default anchor click behavior
      event.preventDefault();

      // Store hash
      var hash = this.hash;

      // Using jQuery's animate() method to add smooth page scroll
      // The optional number (900) specifies the number of milliseconds it takes to scroll to the specified area
      $('html, body').animate({
        scrollTop: $(hash).offset().top
      }, 900, function(){
   
        // Add hash (#) to URL when done scrolling (default click behavior)
        window.location.hash = hash;
      });
    } // End if
  });
  
  $(window).scroll(function() {
    $(".slideanim").each(function(){
      var pos = $(this).offset().top;

      var winTop = $(window).scrollTop();
        if (pos < winTop + 600) {
          $(this).addClass("slide");
        }
    });
  });
})

$(function()
{
    function after_form_submitted(data)
    {
        if(data.result == 'success')
        {
            $('form#reused_form').hide();
            $('#success_message').show();
            $('#error_message').hide();
        }
        else
        {
            $('#error_message').append('<ul></ul>');

            jQuery.each(data.errors,function(key,val)
            {
                $('#error_message ul').append('<li>'+key+':'+val+'</li>');
            });
            $('#success_message').hide();
            $('#error_message').show();

            //reverse the response on the button
            $('button[type="button"]', $form).each(function()
            {
                $btn = $(this);
                label = $btn.prop('orig_label');
                if(label)
                {
                    $btn.prop('type','submit' );
                    $btn.text(label);
                    $btn.prop('orig_label','');
                }
            });

        }//else
    }

	$('#reused_form').submit(function(e)
      {
        e.preventDefault();

        $form = $(this);
        //show some response on the button
        $('button[type="submit"]', $form).each(function()
        {
            $btn = $(this);
            $btn.prop('type','button' );
            $btn.prop('orig_label',$btn.text());
            $btn.text('Sending ...');
        });


                    $.ajax({
                type: "POST",
                url: 'handler.php',
                data: $form.serialize(),
                success: after_form_submitted,
                dataType: 'json'
            });

      });
});
</script>

</body>
</html>


