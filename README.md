# ASSIGNMENT--2-Data-cleaning
The dataset was cleaned by handling missing values, correcting text inconsistencies and typos, removing duplicates, splitting and merging relevant columns, applying proper number and date formats, and using conditional formatting to enhance data analysis and visualization.
1) Handling Missing Values:										
	• Check for missing values in the 'Price' column. How would you handle
 products with missing price information?  

By “mean “Method” or  using a constant data we can replace the missing value.
Here we used we used “ISBLANK” method to replace missing value, missing value beem assigned as “30 “and others remind same
 

	by mean , (average mothod) or using a constant data we can replace tha missing value. Ie mean  or IFBLANK
	• If there are products with missing categories, propose a strategy 
to impute or deal with these missing values effectively.

Ctrl+G---goto—special—blank—ok
Missing data cell been selected assign value “Head set”
Press crtl+enter
All the missing cells of categories assign as Head set	     isblank=if(isblank(
													
2) Correcting Inconsistent Data:										
	• Identify any inconsistent text formats present in the "Product Name" column.

Ans
Using “PROPER” Function we can fix the formats
=proper(B2) – Enter – drag the column

					
	• Identify any typos present in the "Category" column.

Product name electroni to be change to Electronics 
							
	• Use the find and replace function to standardize the text formats in
 the "Product Name" column and fix any typos or 
misspellings in the "Category" column.
Ans:

Using find and replace option we clear the product electroni to electronics
Find &relace – find what :electroni  – replace with: Electronics
Mark :match entire cell contents – Relace all
													
3) Removing Duplicates:											
	• Identify any duplicate rows within the dataset based on the entirety 
of each row, and remove them if any.

Ans:
Select all data
Data—remove duplicate  all duplicate data (3) removed		
													
4) Splitting and Merging Data:										
	• Split the "Product ID" column into two separate columns for 
" Manufacturing Date" and "Country Code". Remove unnecessary characters,
 if any.
Ans:
Using text to column or  flash fill function for split the data
We have used Flashfill here 

	• Merge the "Brand Name" and "Product Name" columns into one column named "Product Brand".
Ans:
Using flash fill or concatenate method we can merge the cell values			
													
5) Number Formatting:											
	• Format the data type of the "Price" column to currency format.
Ans:
Select the price data, from home icon chose Number formatting – select currency from the category –change the sign to dollar – ok 
Price column changed to currency format
						
	• Format the "Manufacturing Date" 
column to display dates in the "DD-MM-YYYY " format.
Ans:
Select the cells and change the data type to date, since there is no year mention the system itself provide year 
							
6) Conditional Formatting:											
	• Apply data bar or color scales conditional formatting in the "Price" column.
Ans:
 Select all cells in the Price column (excluding the header). 
 Go to the Home tab. 
 Click Conditional Formatting. 
 
•	Data Bars → Select a color/style to visually represent values with bars, or
•	Color Scales → Select a two-color or three-color scale to color cells based on their values.
					
	• Create a custom rule for conditional formatting in the "Category" column to highlight cells where the category is "Electronics."
                      Ans:
             Select the cells  
1.	Go to Home → Conditional Formatting → New Rule.
2.	Choose Use a formula to determine which cells to format.
3.	Enter the formula:
=$F2="Electronics"
5.	Click Format.
6.	Choose a fill color, font color, or other formatting.
7.	Click OK, then OK again.
All cells in the Category column containing Electronics will now be highlighted automatically.

