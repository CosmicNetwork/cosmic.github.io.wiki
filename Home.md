`
<!--A Design by W3layouts
Author: W3layout
Author URL: http://w3layouts.com
License: Creative Commons Attribution 3.0 Unported
License URL: http://creativecommons.org/licenses/by/3.0/
-->
<!DOCTYPE HTML>
<html>
<head>
<link href="https://fonts.googleapis.com/css?family=Abel" rel="stylesheet">
<style>
@import url('https://fonts.googleapis.com/css?family=Abel');
</style>
<title>Cosmic Network - Factions</title>
<link href="css/bootstrap.css" rel='stylesheet' type='text/css' />
<link href="css/style.css" rel='stylesheet' type='text/css' />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<link href='http://fonts.googleapis.com/css?family=Roboto:100,300,400,500,700,800' rel='stylesheet' type='text/css'>
<script type="application/x-javascript"> addEventListener("load", function() { setTimeout(hideURLbar, 0); }, false); function hideURLbar(){ window.scrollTo(0,1); } </script>
<script src="js/jquery-1.9.1.min.js"></script>
<!--hover-effect-->
<script src="js/hover_pack.js"></script>
<script type="text/javascript" src="js/jquery.mixitup.min.js"></script>
	<script type="text/javascript">
	$(function () {
		
		var filterList = {
		
			init: function () {
			
				// MixItUp plugin
				// http://mixitup.io
				$('#portfoliolist').mixitup({
					targetSelector: '.portfolio',
					filterSelector: '.filter',
					effects: ['fade'],
					easing: 'snap',
					// call the hover effect
					onMixEnd: filterList.hoverEffect()
				});				
			
			},
			
			hoverEffect: function () {
			
				// Simple parallax effect
				$('#portfoliolist .portfolio').hover(
					function () {
						$(this).find('.label').stop().animate({bottom: 0}, 200, 'easeOutQuad');
						$(this).find('img').stop().animate({top: -30}, 500, 'easeOutQuad');				
					},
					function () {
						$(this).find('.label').stop().animate({bottom: -40}, 200, 'easeInQuad');
						$(this).find('img').stop().animate({top: 0}, 300, 'easeOutQuad');								
					}		
				);				
			
			}

		};
		
		// Run the show!
		filterList.init();
		
		
	});	
	</script>
</head>
<body>
	<!--start header-->
	<div class="header">

	  <div class="header-top">
		<div class="container">
		<div class="logo"><img src="images/C-F.png" alt="?"></div>
			<div class="menu">
			  <a class="toggleMenu" href="#"><img src="images/C-F.png" alt="" /></a>

				<ul class="nav" id="nav">
				   <li><a href="#home" class="scroll">Server Directory</a></li>
				   <li><a href="#services" class="scroll">Services</a></li>
				   <li><a href="#portfolio" class="scroll">Features</a></li>
				   	<li><a href="#staff" class="scroll">Portfolio</a></li>
				   <li><a href="#contact" class="scroll">Contact</a></li>								
				   <div class="clear"></div>
			    </ul>
			</div>							
	        <div class="clear"></div>
	        <script type="text/javascript" src="js/responsive-nav.js"></script>
			<script type="text/javascript" src="js/move-top.js"></script>
			<script type="text/javascript" src="js/easing.js"></script>
			   <script type="text/javascript">
					jQuery(document).ready(function($) {
						$(".scroll").click(function(event){		
							event.preventDefault();
							$('html,body').animate({scrollTop:$(this.hash).offset().top},1200);
						});
					});
				</script>
		   </div>
		 </div>
		 <div class="header-bottom" id="home">
		   <h1>Cosmic Factions</h1>
		   <h2>1.10 Community Factions Server</h2>
		 </div>
	</div>
	<!--end header-->
	<!--start services-->
	<div class="wel" id="services">
		<div class="container">
			<div class="row">
				<h3 class="m_s">Join us here!</h3>
				<div class="m_4"><span class="bottom_lines"> </span></div>
				<p class="ip">CRAFTED.GQ</p>

			</div>
		</div>
	 </div>

	 <!--end services-->
	 <br>
	 <br>
	 	<div class="services" id="services">
		<div class="container">
			<div class="row">
				<h3 class="m_3">Vote for rewards!</h3>
				<div class="m_4"><span class="bottom_line"> </span></div>
				<p class="vote">
				~ Link 1<br>
				~ Link 2<br>
				~ Link 3
				</p>

			</div>
		</div>
	 </div>

	 <!--start portfolio-->
	 <div class="Portfolio1" id="portfolio">
		<div class="container"> 
			    <div class="portfolio_top">
					<div class="portfolio_left">
					  <h3 class="m_5">Cosmic Factions Weekly:</h3>
					  <div class="m_6"><span class="portfolio_line"> </span></div>
					</div>
					<ul id="filters" class="clearfix">
						<li>1.19.17 - 1.26.17</span></li>

					</ul>
				    <div class="clear"></div>
			    </div>
			    
						     <p style="text-align: center;"><br /><span style="color: #ff4d4d;"><strong>1/4/17 - TBD</strong></span><br /><em>Written by DangerRW</em></p>
<hr />
<p style="text-align: center;">&nbsp;</p>
<p style="text-align: center;"><span style="color: #ff4d4d;">STAFF ANNOUNCEMENTS / UPCOMING EVENTS</span></p>
<hr />
<p style="text-align: center;">&nbsp;</p>
<p style="text-align: center;"><em>The first thing on this weekly I would like to say is Happy new year and welcome to the new website and server, have fun!</em><br /><em>We've recently had our staff update, please congratulate the following staff</em><br /><em>members on their promotions:</em></p>
<hr />
<p style="text-align: center;">&nbsp;</p>
<p style="text-align: center;"><em>DangerRW achieved Owner</em></p>
<p style="text-align: center;"><em>Kaiden1104 achieved Owner</em></p>
<p style="text-align: center;"><em>themasterbuddy achieved Head-Admin</em></p>
<p style="text-align: center;"><em>JessicaTV achieved Head-Admin</em></p>
<p style="text-align: center;"><em>Arkhamz achieved Admin</em></p>
<p style="text-align: center;"><em>Dylanmh achieved Admin</em></p>
<p style="text-align: center;"><em>jjconnor achieved Admin</em></p>
<p style="text-align: center;"><em>Xiott achieved Head-Mod</em></p>
<p style="text-align: center;"><em>ReddyYT achieved Head-Mod</em></p>
<p style="text-align: center;"><em>MiroTheHero achieved Head-Mod</em></p>
<p style="text-align: center;"><em>FireDragon12 achieved Mod</em></p>
<p style="text-align: center;"><em>AlexDaBuilder achieved Mod</em></p>
<p style="text-align: center;"><em>FrogBoy16 achieved Mod</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;PLAYER QUOTES</span></p>
<hr />
<p style="text-align: center;"><em>&nbsp;COMING SOON...</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;PLAYER ANNOUNCEMENTS</span></p>
<hr />
<p style="text-align: center;">&nbsp;<em>COMING SOON...</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;QUESTIONS / SUGGESTIONS</span></p>
<hr />
<p style="text-align: center;"><em>&nbsp;COMING SOON...</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;RIDDLE OF THE WEEK</span></p>
<hr />
<p style="text-align: center;"><em>&nbsp;COMING SOON...</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;TOP 5</span></p>
<hr />
<p style="text-align: center;"><em>COMING SOON...</em></p>
<hr />
<p style="text-align: center;"><span style="color: #ff4d4d;">&nbsp;STAFF / PLAYER OF THE WEEK</span></p>
<hr />
<p style="text-align: center;"><em>&nbsp;This week's staff of the week position goes to everyone! Thanks for all the help!</em></p>
<p style="text-align: center;"><em>&nbsp;</em></p>
<p style="text-align: left;"><span style="text-decoration: underline;">1.4.17 - TBD</span></p>
			
						</div>
			</div>																																						
				</div>
		  </div><!-- container -->
	   </div>
	   <!--end portfolio-->
	   <!--start default-->
<style>


/* Base */
body.staff {
  font-family: 'Abel', sans-serif;
  margin: 0;
  padding: 0;
  background-color: lighter;
  background-repeat: no-repeat;
  background-size: cover;
  background-attachment: fixed;
}

/* Accounts */
section.account {
  width: 100%;
  min-height: 80px;
  height: auto;
  padding-top: 20px;
  padding-bottom: 20px;
  background-color: #ff212c;
  margin-bottom: 50px;
}

.account h1 {
  color: whitesmoke;
  text-align: center;
  font-weight: 900;
  font-size: 4rem;
}

.account hr {
  padding: 0;
  width: 10%;
  position: relative;
  bottom: 10px;
  border-color: black;
}

.account h2 {
	color: whitesmoke;
}

.account img {
  position: relative;
  bottom: 30px;
}

.account .row {
  margin-top: 80px;
  text-align: -webkit-center;
}

.account .row h1 {
  font-size: 2.2rem;
  position: relative;
  bottom: 10px;
  font-weight: 300;
  color: whitesmoke;
}

/* Footer */
footer {
  width: 100%;
  min-height: 50px;
  height: auto;
  width: 100%;
  background-color: lighter;
}

footer h2 {
  font-size: 2rem;
  position: relative;
  bottom: 5px;
  color: white;
}

/* Pulse */
@-webkit-keyframes hvr-pulse {
  25% {
    -webkit-transform: scale(1.1);
    transform: scale(1.1);
  }

  75% {
    -webkit-transform: scale(0.9);
    transform: scale(0.9);
  }
}

@keyframes hvr-pulse {
  25% {
    -webkit-transform: scale(1.1);
    transform: scale(1.1);
  }

  75% {
    -webkit-transform: scale(0.9);
    transform: scale(0.9);
  }
}

.hvr-pulse {
  display: inline-block;
  vertical-align: middle;
  -webkit-transform: translateZ(0);
  transform: translateZ(0);
  box-shadow: 0 0 1px rgba(0, 0, 0, 0);
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  -moz-osx-font-smoothing: grayscale;
}
.hvr-pulse:hover, .hvr-pulse:focus, .hvr-pulse:active {
  -webkit-animation-name: hvr-pulse;
  animation-name: hvr-pulse;
  -webkit-animation-duration: 1s;
  animation-duration: 1s;
  -webkit-animation-timing-function: linear;
  animation-timing-function: linear;
  -webkit-animation-iteration-count: infinite;
  animation-iteration-count: infinite;
}
</style>
<!-- Made by Bailey - http://www.mc-market.org/members/20554/ -->
    <meta charset="utf-8">
    <!-- Latest compiled and minified CSS -->
  <body class="staff">
  				<h3 class="m_3">Join us here!</h3>
    <section class="account">
      <div class="container" id="staff">
        <h1>Cosmic Factions Staff</h1>
		<center><h2>Owner:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/DangerRW/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>DangerRW</h1>
            </div>

            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Kaiden1104/100.png" class="hvr-pulse" alt="Error">
			  </center>
              <h1>Kaiden1104</h1>
            </div>

          </div>

        <!-- Copy and Paste Under Here -->
	
      </div>
    </section>
	  <section class="account">
      <div class="container">
		<center><h2>Head-Admin:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/themasterbuddy/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>themasterbuddy</h1>
            </div>

            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/JessicaTV/100.png" class="hvr-pulse" alt="Error">
			  </center>
              <h1>JessicaTV</h1>
</div>
</div>
</div>
</section>
	  <section class="account">
      <div class="container">
		<center><h2>Admin:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Dylanmh/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>DylanMH</h1>
            </div>

            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/SammieXx/100.png" class="hvr-pulse" alt="Error">
			  </center>
              <h1>SammieXx</h1>
            </div>
         <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Arkhamz/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>Arkhamz</h1>
            </div>

</div>
</section>
	  <section class="account">
      <div class="container">
		<center><h2>Head-Mod:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Xiott/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>Xiott</h1>
            </div>

            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/ReddyYT/100.png" class="hvr-pulse" alt="Error">
			  </center>
              <h1>ReddyYT</h1>
            </div>
         <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/MiroTheHero/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>MiroTheHero</h1>
            </div>
</div>

</div>
</section>
	  <section class="account">
      <div class="container">
		<center><h2>Mod:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/FireDragon12/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>FireDragon12</h1>
            </div>

            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/AlexDaBuilder/100.png" class="hvr-pulse" alt="Error">
			  </center>
              <h1>AlexDaBuilder</h1>
            </div>
         <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Frogboy16/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>FrogBoy16</h1>
            </div>
</div>

</div>
</section>
  <section class="account">
      <div class="container">
		<center><h2>HELPER:</h2>
        </center><hr>
          <div class="row">
            <div class="col-md-4">
			<center>
              <img src="https://minotar.net/armor/body/Siwat2545/100.png" class="hvr-pulse" alt="Error">
			</center>
              <h1>Siwat2545</h1>
            </div>

</div>
</section>
	   <!--end default-->
	   <!--start twitter-->
	   <div class="twitter">
	   	<div class="container">
	   	  <div class="twitter_left">
	   		<h3 class="m_21">C-N Twitter</h3>
				<div class="m_22"><span class="default_line"> </span></div>
	   	  </div>
	   	  <i class="icon_twitter"> </i>
	   	  <div class="clear"></div>
	   	  <p class="m_9">Want to stay updated on Cosmic Network server updates, releases and more? Follow our Twitter!<br>
	   	  @CosmicNetworkOG<br>
	   	  <a href="https://twitter.com/cosmicnetworkOG">https://twitter.com/cosmicnetworkOG</a></p>
	   	</div>
	  </div>
	  <!--end twitter-->


	 
      <script type="text/javascript">
			$(document).ready(function() {
			
				var defaults = {
		  			containerID: 'toTop', // fading element id
					containerHoverID: 'toTopHover', // fading element hover id
					scrollSpeed: 1200,
					easingType: 'linear' 
		 		};
				
				
				$().UItoTop({ easingType: 'easeOutQuart' });
				
			});
		</script>
        <a href="#" id="toTop" style="display: block;"><span id="toTopHover" style="opacity: 1;"></span></a>
</body>
</html>
`