Black Box Testing (10 marks)
The student must complete the following black box tests. The actual product and id can be changed

Test No	Proposed Test	Data Entered	Expected Result	Actual Result	Comments
01	Add Product	id = 111,
Name = "Samsung Galaxy S10"	Product added		
02	Add Product	id = 112,
Name = "Samsung Galaxy S20"	Product added		
03	Add Product	id = 113,
Name = "Apple iPhone 11"	Product added		
04	Add Product	id = 114,
Name = "Apple iPhone 12"	Product added		
05	Add Product	id = 115,
Name = "Motorola G9 Plus"	Product added		
06	Add Product
(duplicate ID)	id = 103,
name = "New Product"	Error Message		
07	Add Product
(blank name)	id = 116,
name = ""	Error Message		
08	Remove Product	id = 113	Product removed		
09	Remove Product
(invalid ID)	id = 203	Error Message		
10	Print All Products	Print Chosen	4 products listed		
11	Deliver Product	id = 112,
amount = 8	quantity = 8		
12	Deliver Product
(-ve amount)	id = 112,
amount = -4	Error Message		
13	Sell Product	id = 112,
amount = 2	quantity = 6		
14	Sell Product
(> stock)	id = 112,
amount = 10	quantity = 0		
15	Sell Product
(-ve quantity)	id = 112,
quantity = -2	Error Message		
16	Search Product	name = "Samsung"	1 Product Listed		
17	Low Stock	amount = 2	3 Products Listed	
(duplicate ID)	id = 103,
name = "New Product"	Error Message		
07	Add Product
(blank name)	id = 116,
name = ""	Error Message		
08	Remove Product	id = 113	Product removed		
09	Remove Product
(invalid ID)	id = 203	Error Message		
10	Print All Products	Print Chosen	4 products listed		
11	Deliver Product	id = 112,
amount = 8	quantity = 8		
12	Deliver Product
(-ve amount)	id = 112,
amount = -4	Error Message		
13	Sell Product	id = 112,
amount = 2	quantity = 6		
14	Sell Product
(> stock)	id = 112,
amount = 10	quantity = 0		
15	Sell Product
(-ve quantity)	id = 112,
quantity = -2	Error Message		
16	Search Product	name = "Samsung"	1 Product Listed		
17	Low Stock	amount = 2	3 Products Listed	