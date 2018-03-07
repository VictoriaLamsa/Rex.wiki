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
      background-color: #FF6A07;
      color: #fff;
      padding: 100px 25px;
      font-family: Montserrat, sans-serif;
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
      border: 1px solid #f4511e; 
      border-radius:0 !important;
      transition: box-shadow 0.5s;
  }
  .panel:hover {
      box-shadow: 5px 0px 40px rgba(0,0,0, .2);
  }
  .panel-footer .btn:hover {
      border: 1px solid #f4511e;
      background-color: #fff !important;
      color: #f4511e;
  }
  .panel-heading {
      color: #fff !important;
      background-color: #f4511e !important;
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
      background-color: #f4511e;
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
    <div class="navbar-header">
      <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>                        
      </button>
      <a class="navbar-brand" href=""><img src="images/Rex1b.png"></a>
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
  <h2>Holistic fitness and physical rehabilitation center for dogs</h2> 
  <p></p> 
</div>
</div>

<!-- Container (About Section) -->
<div id="services" class="container-fluid">
  <div class="row">
    <div class="col-sm-8">
      <h2>Welcome to the Rex Center!</h2><br>
      <h4>We offer canine aquatic and physical rehabilitation services. </br></br>Dogs of all ages and physical conditions benefit from exercise and bodywork in our warm water pool. Warm water swimming is low-impact, restorative, and gentle-yet-conditioning. It is a wonderful way to help your pup to recover after injuries or provide a relief and soothing for seniors. We also provide a happy and safe environment for the first timer swimmers. Our swim coaches will guide and support them to become confident and strong swimmers while having a great time!</br></br>If your dog has a specific medical condition we recommend that you consult with your veterinarian before booking the swim.</h4>
     
      
    </div>
<div id="front">
    <div class="col-sm-4">
      <img src="images/labpup2s.jpg">
    </div>
  </div>
</div>
</div>

	  
	  
	  <div id="services" class="container-fluid text-center bg-grey">
	    
	    <h2>What we offer</h2>
	    <br>
				
	    <div class="row slideanim">
			
	             <div class="col-lg-4">
               <img src="images/baci1.jpg" style="img-circle">
	             
	               <h2>Rehab</h2>
	               <p>Swimming can help to strengthen and tone muscles. Swimming is a low-impact, non-weightbearing exercise that can be greatly benefitial for arthritis and dysplasia or to aid after neurological and orthophedical procedures. Your pup will receive bodywork in the warm pool which can help to speed up the recovery.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/kenji5.jpg" style="img-circle">
	               <h2>Seniors</h2>
	               <p>Swimming can improve cardiovascular health while toning and strengthening the muscles. It promotes full range-of-motion and blood circulation. Your pup will receive bodywork, floating and streching in the pool. All this can help with stiffness, joint pain, appetite, and a good night sleep.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/puppysurf2.jpg" style="img-circle">
	               <h2>Learn to swim</h2>
	               <p>Our warm water pool and skilled swim coaches can help your pup to learn to swim and be comfortable and confident in the water. Some pups are natural swimmers while others might need help. Our pool is full of toys and treats and our joyful coaches have lot's of exprience in working with all ages and breeds.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/hooli2.jpg" style="img-circle">
	               <h2>Overweight pups</h2>
	               <p>Swimming can provide safe, joint-friendly exercise for overweight pups while speeding up the metabolism. Exercise and diet are the key toward a weight-loss and a healthy, happy pup.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/pw1.jpg" style="img-circle">
	               <h2>Open swims</h2>
	               <p>Our Open swims are independent swims with no swim coach in the pool with the pup. Your pup has to be a confident and skillful swimmer with a way to stay engaged with you and the pool (toys / treats / pure joy to swim). Your pup has to attend a New Client Initial Swim and be approved by our swim coaches before he can book an open swim.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	             <div class="col-lg-4">
	               <img src="images/hudsonlucy6.jpg" style="img-circle">
	               <h2>Multiple dog swims</h2>
	               <p>Dogs from same household or the ones that know each other and get along well, might be able to swim together after completing New Cient Initial Swims. Sometimes one of the pups might need some extra work on his/her swim skills which can be combined to two dog assisted (coached) swim. Please talk to our swim coaches to see if your dogs are a good fit for this.</p>
	              
	             </div><!-- /.col-lg-4 -->
				 
	           </div><!-- /.row -->
</div>
		
	   
	  
	  
<div id="newclients" class="container-fluid">
  <div class="row">
	  
    <div class="col-sm-8">
      <h2>New Clients</h2><br>
	  <h4>Our "New Client Initial Swim" is a 45min private session with your own swim coach guiding and supporting your pup all the time. After checking in we will proceed to our warm indoor pool area where swim coach will gently intoroduce your pup to the pool. Depending on the individual needs of your pup, the swim coach will focus on physical theraphy, bodywork, swimming techinque, confidence, exercise, relaxation and toy or treat play. We have plenty of toys, treats and towels at the pool but you are also welcomed to bring your pups favorites.
	  </br></br>  Please book a "New Client Initial Swim" session thorugh our secured MBO booking software or contact us directly. All our swims have a 24h cancellation policy. If you don't receive an email confirmation after booking your swim, please contact us as you might not have a swim booked!</h4>
	  
  </div>
  
	  <div id="newclientimage">
	      <div class="col-sm-4">
	  <img src="images/sharik1.jpg">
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
  </div>
    </div>
  </div>
</div>






<!-- Container (Pricing Section) -->
<div id="pricing" class="container-fluid">
  <div class="text-center">
    <h2>Pricing</h2>
    <h4>Our swims have 24 hour cancellation policy</h4>
  </div>
  <div class="row slideanim">
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>New Client Initial Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>45min</strong> </p>
          <p><strong>Private session</strong></p>
          <p><strong>Swim coach</strong></p>
          <p><strong>Everything included</strong></p>
		  
        </div>
        <div class="panel-footer">
          <h3>$65</h3>
          <h4>If you have 2 under 20lbs dogs you can bring them both to a same session for $85</h4>
        </div>
      </div>      
    </div>     
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>Coached / Assisted Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>25min or 50min</strong></p>
          <p><strong>Private session</strong></p>
          <p><strong>Swim coach</strong></p>
          <p><strong>Everything included</strong></p>
		  
          
          <p></p>
          <p>Please see MBO for 2 dog pricing or contact us directly.</p>
        </div>
        <div class="panel-footer">
          <h3>$55 / $111</h3>
          <h3>package price $47 / $100</h3>
		  
          <h4></h4>
        </div>
      </div>      
    </div>       
    <div class="col-sm-4 col-xs-12">
      <div class="panel panel-default text-center">
        <div class="panel-heading">
          <h1>Open Swim</h1>
        </div>
        <div class="panel-body">
          <p><strong>25min or 50min</strong> </p>
          <p><strong>Private session</strong> </p>
          <p><strong>NO SWIM COACH</strong> </p>
          <p><strong>Bring your own towels</strong></p>
		  
          <p>Please see MBO or ask us directly about 2 dog swims</p>
		  
        </div>
        <div class="panel-footer">
          <h3>$37 / $ xx</h3>
          <h3>package price $ 33 / $ xx</h3>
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
			<h4>If you are looking for a veterinary evaluation, orthostethic braces or water treadmill and physical exercise services, please contact A Well Adjusted Pet</h4>
		
      <p>Contact us and we'll get back to you shortly.</p>
      <p><span class="glyphicon glyphicon-map-marker"></span> San Francisco, US</p>
      <p><span class="glyphicon glyphicon-phone"></span> +00 1515151515</p>
      <p><span class="glyphicon glyphicon-envelope"></span> myemail@something.com</p>
    </div>
    <div class="col-sm-7 slideanim">
      <div class="row">
        <div class="col-sm-6 form-group">
          <input class="form-control" id="name" name="name" placeholder="Name" type="text" required>
        </div>
        <div class="col-sm-6 form-group">
          <input class="form-control" id="email" name="email" placeholder="Email" type="email" required>
        </div>
      </div>
      <textarea class="form-control" id="comments" name="comments" placeholder="Comment" rows="5"></textarea><br>
      <div class="row">
        <div class="col-sm-12 form-group">
          <button class="btn btn-default pull-right" type="submit">Send</button>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- Add Google Maps -->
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
<!--
To use this code on your website, get a free API key from Google.
-->

<footer class="container-fluid text-center">
  <a href="#myPage" title="To Top">
    <span class="glyphicon glyphicon-chevron-up"></span>
  </a>
  <p>Bootstrap <a href="https://www.w3schools.com" title="Visit" </a></p>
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
</script>

</body>
</html>


