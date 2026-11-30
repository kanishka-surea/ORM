# Ex02 Django ORM Web Application
## Date: 30/11/2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).



## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
tml>
<html>
<head>
    <title>Online Food Delivery Management</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 20px;
        }

        h1, h2 {
            text-align: center;
            color: #333;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: white;
        }

        th {
            background-color: #ff7043;
            color: white;
            padding: 12px;
        }

        td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: center;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
    </style>
</head>

<body>

    <h1>Online Food Delivery Management System</h1>
    <h2>Customer Order Details</h2>

    <table>
        <tr>
            <th>ID</th>
            <th>Customer Name</th>
            <th>Restaurant</th>
            <th>Food Item</th>
            <th>Quantity</th>
            <th>Price</th>
            <th>Delivery Address</th>
            <th>Order Status</th>
        </tr>

        {% for order in orders %}
        <tr>
            <td>{{ order.id }}</td>
            <td>{{ order.customer_name }}</td>
            <td>{{ order.restaurant_name }}</td>
            <td>{{ order.food_item }}</td>
            <td>{{ order.quantity }}</td>
            <td>₹{{ order.price }}</td>
            <td>{{ order.delivery_address }}</td>
            <td>{{ order.order_status }}</td>
        </tr>
        {% empty %}
        <tr>
            <td colspan="8">No orders available.</td>
        </tr>
        {% endfor %}

    </table>

</body>
</html>



## OUTPUT

Include the screenshot of your admin page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1d80e16d-22c4-4942-aa6a-4ac3ce86184a" />


## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
