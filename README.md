<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Learning Management System</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
}

body{
background:#f4f6f9;
}

header{
background:#2563eb;
color:white;
padding:15px 50px;
display:flex;
justify-content:space-between;
align-items:center;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

.hero{
height:80vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
background:linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
url('https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=1200');
background-size:cover;
color:white;
}

.hero h1{
font-size:50px;
}

.hero p{
margin:15px 0;
font-size:18px;
}

.btn{
background:#2563eb;
padding:12px 25px;
border:none;
color:white;
border-radius:5px;
cursor:pointer;
}

.section{
padding:60px 50px;
}

.section h2{
text-align:center;
margin-bottom:30px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:white;
padding:20px;
border-radius:10px;
box-shadow:0 2px 10px rgba(0,0,0,.1);
text-align:center;
}

.login-box{
max-width:400px;
margin:auto;
background:white;
padding:30px;
border-radius:10px;
box-shadow:0 2px 10px rgba(0,0,0,.1);
}

input{
width:100%;
padding:10px;
margin:10px 0;
}

footer{
background:#111827;
color:white;
text-align:center;
padding:20px;
}
</style>
</head>

<body>

<header>
<h2>LMS Portal</h2>

<nav>
<a href="#home">Home</a>
<a href="#courses">Courses</a>
<a href="#login">Login</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero" id="home">
<div>
<h1>Learning Management System</h1>
<p>Manage Courses, Notes, Assessments & Student Progress</p>
<button class="btn">Get Started</button>
</div>
</section>

<section class="section" id="courses">
<h2>Available Courses</h2>

<div class="cards">

<div class="card">
<h3>Python Programming</h3>
<p>Learn Python from basics to advanced.</p>
</div>

<div class="card">
<h3>Web Development</h3>
<p>HTML, CSS, JavaScript and Bootstrap.</p>
</div>

<div class="card">
<h3>Database Management</h3>
<p>Learn MySQL and SQL concepts.</p>
</div>

<div class="card">
<h3>Data Structures</h3>
<p>Master DSA concepts and coding.</p>
</div>

</div>
</section>

<section class="section" id="login">
<h2>Student Login</h2>

<div class="login-box">
<input type="text" placeholder="Enter Username">
<input type="password" placeholder="Enter Password">
<button class="btn" onclick="login()">Login</button>
</div>
</section>

<section class="section" id="contact">
<h2>Contact Us</h2>

<div class="login-box">
<form action="https://formspree.io/f/XXXXX" method="POST">

<input type="text" name="name" placeholder="Your Name" required>

<input type="email" name="email" placeholder="Your Email" required>

<input type="text" name="message" placeholder="Your Message" required>

<button class="btn" type="submit">Send Message</button>

</form>
</div>
</section>

<footer>
<p>© 2026 Learning Management System | Frontend Project</p>
</footer>

<script>
function login(){
alert("Login Successful (Demo)");
}
</script>

</body>
</html>
