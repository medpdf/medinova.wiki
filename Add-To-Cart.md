let cart = [];

function addToCart(book) {
    cart.push(book);
    alert(book + " added to cart!");
    localStorage.setItem('cart', JSON.stringify(cart)); // Save cart in local storage
}

function loadCart() {
    cart = JSON.parse(localStorage.getItem('cart')) || [];
    document.getElementById('cart-count').textContent = cart.length;
}
