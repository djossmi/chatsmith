<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OUR ENVIRONMENT</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1600&q=80');
    background-size:cover;
    background-attachment:fixed;
    background-position:center;
    color:white;
}

.overlay{
    background:rgba(0,0,0,0.7);
}

header{
    text-align:center;
    padding:40px;
}

header h1{
    font-size:55px;
    color:lime;
}

header p{
    font-size:20px;
}

nav{
    background:#006400;
    text-align:center;
    padding:15px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:15px;
    font-weight:bold;
}

section{
    padding:40px;
}

.card{
    background:rgba(255,255,255,0.1);
    padding:25px;
    border-radius:15px;
    margin-bottom:25px;
}

h2{
    color:#7CFC00;
    margin-bottom:15px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.gallery img{
    width:100%;
    height:220px;
    object-fit:cover;
    border-radius:15px;
}

ul li{
    margin:10px 0;
}

.rules{
    background:#8B0000;
    padding:20px;
    border-radius:15px;
}

.contact{
    background:#004d00;
    padding:25px;
    border-radius:15px;
}

.signin{
    background:rgba(255,255,255,0.15);
    padding:30px;
    border-radius:15px;
}

input{
    width:100%;
    padding:12px;
    margin-top:10px;
    margin-bottom:15px;
    border:none;
    border-radius:8px;
}

button{
    background:green;
    color:white;
    border:none;
    padding:12px 25px;
    border-radius:8px;
    cursor:pointer;
}

button:hover{
    background:darkgreen;
}

footer{
    text-align:center;
    padding:40px;
    font-size:20px;
}

.thankyou{
    font-size:80px;
}

.accept-box{
    margin-top:15px;
}

</style>
</head>
<body>

<div class="overlay">

<header>
<h1>🌍 OUR ENVIRONMENT 🌍</h1>
<p>Protecting Nature for Future Generations</p>
</header>

<nav>
<a href="#about">About</a>
<a href="#resources">Natural Resources</a>
<a href="#conservation">Conservation</a>
<a href="#mitigation">Mitigation</a>
<a href="#rules">Rules</a>
<a href="#contact">Contact</a>
<a href="#signin">Sign In</a>
</nav>

<section id="about">
<div class="card">
<h2>About the Environment</h2>
<p>
The environment consists of all living and non-living things around us.
It includes air, water, land, plants, animals, forests, mountains, minerals,
and human activities. A healthy environment supports life and economic development.
</p>
</div>
</section>

<section id="resources">
<div class="card">
<h2>Natural Resources</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e" alt="Forest">

<img src="https://images.unsplash.com/photo-1500375592092-40eb2168fd21" alt="Water Resource">

<img src="https://images.unsplash.com/photo-1472396961693-142e6e269027" alt="Wildlife">

<img src="https://images.unsplash.com/photo-1466611653911-95081537e5b7" alt="Mountains">

</div>

<br>

<ul>
<li>Forests</li>
<li>Wildlife</li>
<li>Water Bodies</li>
<li>Minerals</li>
<li>Land and Soil</li>
<li>Air Resources</li>
<li>Wetlands</li>
<li>Energy Resources</li>
</ul>

</div>
</section>

<section id="conservation">
<div class="card">
<h2>How to Conserve the Environment</h2>

<ul>
<li>Plant more trees.</li>
<li>Avoid littering.</li>
<li>Practice recycling.</li>
<li>Use renewable energy.</li>
<li>Conserve water.</li>
<li>Reduce plastic use.</li>
<li>Protect wildlife habitats.</li>
<li>Practice sustainable agriculture.</li>
<li>Prevent bush burning.</li>
<li>Proper waste management.</li>
</ul>

</div>
</section>

<section id="mitigation">
<div class="card">
<h2>Mitigation of Negative Environmental Impacts</h2>

<ul>
<li>Control industrial pollution.</li>
<li>Reduce greenhouse gas emissions.</li>
<li>Encourage environmental education.</li>
<li>Promote public transport.</li>
<li>Use clean cooking technologies.</li>
<li>Restore degraded ecosystems.</li>
<li>Protect wetlands and forests.</li>
<li>Enforce environmental laws.</li>
<li>Use eco-friendly technologies.</li>
<li>Adopt climate-smart farming practices.</li>
</ul>

</div>
</section>

<section id="rules">
<div class="rules">
<h2>Website Rules and Regulations</h2>

<ul>
<li>Respect all environmental information provided.</li>
<li>Do not upload harmful content.</li>
<li>Avoid spreading false environmental information.</li>
<li>Respect other users.</li>
<li>Protect your login credentials.</li>
<li>Use the website responsibly.</li>
<li>Follow environmental conservation principles.</li>
<li>Any misuse may lead to account suspension.</li>
</ul>

<div class="accept-box">
<input type="checkbox" id="agree">
<label for="agree">
I have read and accepted the Rules and Regulations.
</label>
</div>

</div>
</section>

<section id="contact">
<div class="contact">
<h2>Contact Information</h2>

<p><strong>Email 1:</strong> ogwengsolomonsmith2@gmail.com</p>
<p><strong>Email 2:</strong> ogwengsolomonsmith7@gmail.com</p>

<br>

<p><strong>Phone 1:</strong> 0750084224</p>
<p><strong>Phone 2:</strong> 0776165555</p>

</div>
</section>

<<section id="signin">

<h2 style="text-align:center;">Sign In</h2>

<div class="signin">

<form>

<input type="text" placeholder="Full Name" required>

<input type="email" placeholder="Email Address" required>

<input type="password" placeholder="Password" required>

<h3>Rules and Regulations</h3>

<div style="height:150px;overflow:auto;border:1px solid #ccc;padding:10px;margin-bottom:15px;">

<ul>
<li>Respect all users of the website.</li>
<li>Do not post harmful information.</li>
<li>Protect the environment.</li>
<li>Follow environmental conservation guidelines.</li>
<li>Do not misuse website resources.</li>
<li>Respect copyright laws.</li>
<li>Keep your account secure.</li>
<li>Use the website responsibly.</li>
</ul>

</div>

<label>
<input type="checkbox" required>
I have read and accepted the Rules and Regulations.
</label>

<br><br>

<button type="submit">Sign In</button>

</form>

</div>

</section>
</form>

</div>
</section>

<footer>

<h2>Thank You for Visiting Our Environment Website</h2>

<div class="thankyou">
🙏
</div>

<p>Together We Can Protect Our Environment.</p>

</footer>

</div>

<script>

function validateAgreement(){

let agree=document.getElementById("agree");

if(!agree.checked){
alert("Please accept the Rules and Regulations before signing in.");
return false;
}

alert("Welcome to OUR ENVIRONMENT Website!");
return true;
}

</script>

</body>
</html><section id="subscription">
<h2 style="text-align:center;">Subscribe With Your Phone Number</h2>

<div class="signin">
<form>
<input type="tel" placeholder="Enter Your Phone Number" required>
<button type="submit">Subscribe</button>
</form>
</div>

</section>