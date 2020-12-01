IDE is saved in folder - myimages


### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Apple Trainers" | Product added |Product Added  | Product Added |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Trainers" | Product added | Product Added | Product Added |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added | Product Added | Product Added |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added | Product Added | Product Added |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added | Product Added | Product Added |
| 06 | Add Product<br/>(duplicate ID) | id = 115,<br/> name = "thisshouldntwork" | Error Message | This product has a duplicate ID | N/A |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Product not added | Please enter a valid word |
| 08 | Remove Product | id = 101| Product removed | You have removed product: 101 | N/A |
| 09 | Remove Product<br/>(invalid ID) | id = 211| Error Message | This product has been deleted | Need to add code to prevent ID's not stored being deleted |
| 10 | Print All Products | Print Chosen | 4 products listed | All products printed | N/A |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 | Product ID 112, 9 units delivered | N/A |
| 12 | Deliver Product<br/>(-ve amount) | id = 104,<br/>amount = -4 | Error Message | No error message, stock quantity not updated | Need to add a negative quantity error message |
| 13 | Sell Product | id = 108,<br/> amount = 2 | quantity = 8 | Quantity reduces by 1 | Need to add code to allow for more than 1 quantity to be sold |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 | Quantity reduces by 1 | Need to add code to allow for more than 1 quantity to be sold  |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message | Quantity reduces by 1 | Need to add code to allow for more than 1 quantity to be sold |
| 16 | Search Product | name = "Nike" | 2 Product Listed | All products containing 'Nike' are listed | N/A |
| 17 | Low Stock | amount = 8 | 3 Products Listed | 8 products listed | All products have less than 3 units and are restocked to have 8 |


## Evaluation (10  Marks)
* Improve the rename function as it doesn't work
* When selling a product it only reduces by one at a time
* Add prices to the products
* Change the colour to make the UI look better
* Add code to adding a product so that the system automatically generates an ID






