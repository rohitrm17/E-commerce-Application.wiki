## Finding the entities
1. Customers:{Cname,CAddress,CMobileNum,Custid,Ctransid,email_id,password}
2. Sellers:{Sname,Sid,Saddress,pid,wid}
3. Administrator:{Adname,AdId,Wid}
4. Shipment:{cid,Address,areaCode,shipmentCharges}
5. Product:{Pname,Brand,Pid,Cost,availability,wid}
6. Reviews:{Rid,Ratings,RText,Cid}
7. Transaction:{Cid,Tid,Tamount,Tmode,Tfrom,Tto}
8. Category of customers:{cid,c_type,cname}
9. Cart:{NumOfitems,pid,cid}
10. Warehouse;{Wid,pid,itemsAvailability}

## Finding the relations
1. Sell - relation between sellers and product and Warehouse
2. Buys - relation between customer and product
3. Write - relation between customer and review
4. Pay - relation between customer and transaction
5. Administrate - relation between administrator and Warehouse and product
6. Add_item - relation between customer and cart
7. Type of customer - relation between customer and category of customers
8. Shipping - sellers and shipment
9. Delivery - customer and shipment

## Features and functions
1. Displaying the product details
2. Searching the product
3. Filter
4. Sort by
5. Displaying only selected category
6. Authentication
7. Displaying the wish list
8. Payment methods
9. Displaying discounts
10. Displaying the reviews
11. Displaying the products purchased by the customer
12. Generating the bill
13. Delete a product from the wishlist