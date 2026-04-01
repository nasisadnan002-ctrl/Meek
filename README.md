# Meek
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Meek - Panjabi Store</title>

<style>

body{
font-family: Arial;
margin:0;
background:#f5f5f5;
}

/* Header */

header{
background:black;
color:white;
padding:15px;
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-size:24px;
font-weight:bold;
}

.cart{
background:white;
color:black;
padding:8px 15px;
border-radius:20px;
cursor:pointer;
}

/* Products */

.container{
padding:40px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
}

.product{
background:white;
border-radius:10px;
padding:15px;
text-align:center;
box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

.product img{
width:100%;
border-radius:10px;
}

.price{
color:green;
font-weight:bold;
margin:10px 0;
}

button{
background:black;
color:white;
border:none;
padding:10px 15px;
border-radius:6px;
cursor:pointer;
}

/* Cart Popup */

.cartBox{
position:fixed;
right:20px;
top:80px;
background:white;
width:300px;
padding:20px;
border-radius:10px;
box-shadow:0 5px 20px rgba(0,0,0,0.2);
display:none;
}

.cartItem{
display:flex;
justify-content:space-between;
margin-bottom:10px;
}

.checkout{
width:100%;
margin-top:10px;
background:green;
}

</style>
</head>

<body>

<header>
<div class="logo">Meek</div>
<div class="cart" onclick="toggleCart()">
Cart (<span id="cartCount">0</span>)
</div>
</header>

<div class="container">

<h2>Premium Panjabi Collection</h2>

<div class="products">

<div class="product">
<img src="https://i.imgur.com/1.jpg">
<h3>Classic White Panjabi</h3>
<p class="price">৳1200</p>
<button onclick="addToCart('Classic White Panjabi',1200)">Add to Cart</button>
</div>

<div class="product">
<img src="https://i.imgur.com/2.jpg">
<h3>Royal Black Panjabi</h3>
<p class="price">৳1500</p>
<button onclick="addToCart('Royal Black Panjabi',1500)">Add to Cart</button>
</div>

<div class="product">
<img src="https://i.imgur.com/3.jpg">
<h3>Golden Festive Panjabi</h3>
<p class="price">৳1800</p>
<button onclick="addToCart('Golden Festive Panjabi',1800)">Add to Cart</button>
</div>

</div>
</div>


<div class="cartBox" id="cartBox">
<h3>Your Cart</h3>
<div id="cartItems"></div>
<button class="checkout">Checkout</button>
</div>


<script>

let cart=[]
let count=0

function addToCart(name,price){

cart.push({name,price})
count++

document.getElementById("cartCount").innerText=count

renderCart()

}

function renderCart(){

let cartItems=document.getElementById("cartItems")
cartItems.innerHTML=""

cart.forEach(item=>{
cartItems.innerHTML+=`
<div class="cartItem">
<span>${item.name}</span>
<span>৳${item.price}</span>
</div>
`
})

}

function toggleCart(){

let box=document.getElementById("cartBox")

if(box.style.display==="block"){
box.style.display="none"
}
else{
box.style.display="block"
}

}

</script>

</body>
</html>
