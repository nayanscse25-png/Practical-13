# Practical-13
<html>
<head>
<title>Bootstrap Mini Website</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<style>
body{
    background:#f8f9fa;
}
.hero{
    background:#0d6efd;
    color:white;
    padding:60px 20px;
    text-align:center;
}
footer{
    background:#212529;
    color:white;
    padding:15px;
    text-align:center;
    margin-top:30px;
}
</style>
</head>

<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
<div class="container">
<a class="navbar-brand" href="#">MiniSite</a>

<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
<span class="navbar-toggler-icon"></span>
</button>

<div class="collapse navbar-collapse" id="menu">
<ul class="navbar-nav ms-auto">
<li class="nav-item"><a class="nav-link active" href="#">Home</a></li>
<li class="nav-item"><a class="nav-link" href="#">About</a></li>

<!-- Dropdown -->
<li class="nav-item dropdown">
<a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">Services</a>
<ul class="dropdown-menu">
<li><a class="dropdown-item" href="#">Web Design</a></li>
<li><a class="dropdown-item" href="#">SEO</a></li>
<li><a class="dropdown-item" href="#">Marketing</a></li>
</ul>
</li>

<li class="nav-item"><a class="nav-link" href="#">Contact</a></li>
</ul>
</div>
</div>
</nav>

<!-- Hero -->
<section class="hero">
<h1>Welcome to Mini Website</h1>
<p>Responsive Bootstrap Design</p>
<button class="btn btn-light" data-bs-toggle="modal" data-bs-target="#myModal">Open Modal</button>
</section>

<div class="container mt-4">

<!-- Breadcrumb -->
<nav>
<ol class="breadcrumb">
<li class="breadcrumb-item"><a href="#">Home</a></li>
<li class="breadcrumb-item"><a href="#">Pages</a></li>
<li class="breadcrumb-item active">Contact</li>
</ol>
</nav>

<!-- Responsive Layout -->
<div class="row g-4">

<div class="col-lg-6 col-md-12">
<h3>About Us</h3>
<p>This website changes layout automatically for mobile, tablet and desktop screens.</p>
</div>

<!-- Form -->
<div class="col-lg-6 col-md-12">
<h3>Contact Form</h3>

<form>
<div class="mb-3">
<input type="text" class="form-control" placeholder="Enter Name">
</div>

<div class="mb-3">
<input type="email" class="form-control" placeholder="Enter Email">
</div>

<div class="mb-3">
<textarea class="form-control" rows="4" placeholder="Message"></textarea>
</div>

<button type="submit" class="btn btn-primary">Submit</button>
</form>
</div>

</div>
</div>

<!-- Modal -->
<div class="modal fade" id="myModal">
<div class="modal-dialog">
<div class="modal-content">

<div class="modal-header">
<h5 class="modal-title">Bootstrap Modal</h5>
<button type="button" class="btn-close" data-bs-dismiss="modal"></button>
</div>

<div class="modal-body">
Hello! This is a popup modal window.
</div>

<div class="modal-footer">
<button class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
</div>

</div>
</div>
</div>

<!-- Footer -->
<footer>
<p>© 2026 Mini Website</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
