<h1>🛍️ YatraKart — Full-Stack E-Commerce Platform</h1>

<p>
  <strong>YatraKart</strong> is a full-stack e-commerce platform built with the
  <strong>MERN stack</strong>. It provides a complete shopping experience with
  product browsing, search, filtering, cart management, authentication,
  checkout, online payments, order history, and order tracking.
  A separate admin panel is included for managing products and customer orders.
</p>

<p>
  <strong>Frontend:</strong> React &nbsp; | &nbsp;
  <strong>Backend:</strong> Node.js + Express &nbsp; | &nbsp;
  <strong>Database:</strong> MongoDB &nbsp; | &nbsp;
  <strong>Payments:</strong> Stripe &nbsp; | &nbsp;
  <strong>Images:</strong> Cloudinary
</p>

<p>
  <a href="https://yatrakart.vercel.app">🌐 Live Customer Website</a>
  &nbsp; | &nbsp;
  <a href="https://yatrakart-admin.vercel.app">🔐 Admin Dashboard</a>
</p>

<hr>

<h2>💳 Demo Payment (Stripe Test Mode)</h2>

<p>
  YatraKart uses <strong>Stripe Test Mode</strong>. No real money is charged.
  Use the test card below at checkout:
</p>

<table>
  <tr>
    <th>Field</th>
    <th>Value</th>
  </tr>
  <tr>
    <td>Card Number</td>
    <td><code>4242 4242 4242 4242</code></td>
  </tr>
  <tr>
    <td>Expiry Date</td>
    <td>Any future date (e.g., <code>12/34</code>)</td>
  </tr>
  <tr>
    <td>CVC</td>
    <td>Any 3 digits (e.g., <code>123</code>)</td>
  </tr>
  <tr>
    <td>ZIP / Postal Code</td>
    <td>Any value (e.g., <code>12345</code>)</td>
  </tr>
</table>

<p>
  <strong>Test a declined payment:</strong> use <code>4000 0000 0000 9995</code>.
</p>

<p>
  <strong>Note:</strong> This card works only when the backend uses a
  Stripe test secret key (starts with <code>sk_test_</code>).
</p>

<hr>

<h2>📌 About the Project</h2>

<p>
  YatraKart is designed as a modern e-commerce application where customers
  can discover products, search and filter the catalog, manage their shopping
  cart, place orders, make payments, and track their orders.
</p>

<p>
  The project also includes a dedicated admin dashboard where administrators
  can add and remove products and manage customer orders.
</p>

<hr>

<h2>✨ Key Features</h2>

<h3>🛒 Customer Features</h3>

<ul>
  <li><strong>Product Browsing</strong> — Browse the latest collections and best-selling products.</li>
  <li><strong>Product Search</strong> — Search products by name using the global search bar.</li>
  <li><strong>Category Filtering</strong> — Filter products by category such as Men, Women, and Kids.</li>
  <li><strong>Subcategory Filtering</strong> — Further filter products by Topwear, Bottomwear, and Winterwear.</li>
  <li><strong>Product Sorting</strong> — Sort products by price from low to high or high to low.</li>
  <li><strong>Product Details</strong> — View product images, descriptions, prices, available sizes, and related products.</li>
  <li><strong>Shopping Cart</strong> — Add products with selected sizes, update quantities, and remove items.</li>
  <li><strong>Persistent Cart</strong> — Guest carts are saved locally and survive page refreshes. Authenticated users' carts are stored in MongoDB and restored after login.</li>
  <li><strong>User Authentication</strong> — Register and log in using JWT-based authentication.</li>
  <li><strong>User Profile</strong> — View account information such as name and email.</li>
  <li><strong>Checkout</strong> — Enter delivery information and choose a payment method. Login is required.</li>
  <li><strong>Cash on Delivery</strong> — Place orders using COD.</li>
  <li><strong>Stripe Payments</strong> — Complete online payments using Stripe Checkout.</li>
  <li><strong>Order History</strong> — View previously placed orders and their details.</li>
  <li><strong>Order Tracking</strong> — View the current status of an order.</li>
  <li><strong>Responsive Design</strong> — Customer interface works across desktop and mobile screen sizes.</li>
</ul>

<h3>🔑 Admin Features</h3>

<ul>
  <li><strong>Admin Authentication</strong> — Secure login for administrators.</li>
  <li><strong>Add Products</strong> — Add products with name, description, price, category, subcategory, sizes, images, and bestseller status.</li>
  <li><strong>Product Management</strong> — View products currently available in the store.</li>
  <li><strong>Delete Products</strong> — Remove products using their MongoDB product ID.</li>
  <li><strong>Cloudinary Uploads</strong> — Product images are uploaded and hosted using Cloudinary.</li>
  <li><strong>Order Management</strong> — View customer orders and order details.</li>
  <li><strong>Order Status Updates</strong> — Update order status from the admin dashboard.</li>
  <li><strong>Cart Synchronization</strong> — When a product is deleted, it is also removed from users' saved carts.</li>
</ul>

<hr>

<h2>🧠 How the Application Works</h2>

<h3>Customer Flow</h3>

<pre>
User
 ↓
React Frontend
 ↓
Browse / Search / Filter Products
 ↓
Product Details
 ↓
Select Size
 ↓
Add to Cart
 ↓
Checkout (login required)
 ↓
COD / Stripe
 ↓
Order Created
 ↓
Order History
 ↓
Order Tracking
</pre>

<h3>Backend Flow</h3>

<pre>
React Frontend
      ↓
     Axios
      ↓
Express.js REST API
      ↓
Controllers
      ↓
Mongoose Models
      ↓
MongoDB
</pre>

<h3>Product Image Flow</h3>

<pre>
Admin uploads image
       ↓
Backend
       ↓
Cloudinary
       ↓
Cloudinary returns image URL
       ↓
MongoDB stores product data + image URL
       ↓
Frontend displays image
</pre>

<h3>Stripe Payment Flow</h3>

<pre>
Customer Checkout
       ↓
Frontend sends order information
       ↓
Backend creates Stripe Checkout Session
       ↓
Customer completes payment on Stripe
       ↓
Stripe redirects to verification page
       ↓
Backend verifies the payment
       ↓
Order payment status is updated
       ↓
Customer is redirected to Orders
</pre>

<hr>

<h2>🏗️ Project Architecture</h2>

<pre>
YatraKart/
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── Pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── .env
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── .env
│   └── package.json
│
├── admin/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   ├── public/
│   ├── .env
│   └── package.json
│
├── README.md
└── .gitignore
</pre>

<hr>

<h2>💻 Technology Stack</h2>

<h3>Frontend</h3>
<ul>
  <li>React.js</li>
  <li>React Hooks</li>
  <li>React Router</li>
  <li>Context API</li>
  <li>Axios</li>
  <li>Tailwind CSS</li>
</ul>

<h3>Backend</h3>
<ul>
  <li>Node.js</li>
  <li>Express.js</li>
  <li>MongoDB</li>
  <li>Mongoose</li>
  <li>REST APIs</li>
</ul>

<h3>Authentication</h3>
<ul>
  <li>JWT (JSON Web Tokens)</li>
  <li>bcrypt</li>
</ul>

<h3>Third-Party Services</h3>
<ul>
  <li>Stripe — Online payment processing</li>
  <li>Cloudinary — Product image hosting</li>
</ul>

<hr>

<h2>📂 Main Application Areas</h2>

<table>
  <tr>
    <th>Application</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>Customer shopping interface</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>REST API, authentication, orders, cart, products, and payments</td>
  </tr>
  <tr>
    <td><strong>Admin</strong></td>
    <td>Product and order management dashboard</td>
  </tr>
</table>
