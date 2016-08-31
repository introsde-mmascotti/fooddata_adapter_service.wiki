#Fooddata adapter service
This webservice adapts the data retrieved from the [Nutritionix REST api](https://www.nutritionix.com/business/api) 
for the [Recipe service](https://github.com/introsde-mmascotti/recipe_service) and the 
[Recipe storage service](https://github.com/introsde-mmascotti/recipe_storage_service).  

##System requirements
The Nutritionix api is accessed via [Mashape](https://market.mashape.com/msilverman/nutritionix-nutrition-database), so the webservice requires a system environment variable named *mashape_key* which contains the key for accessing the Nutritionix webservice via Mashape.

#Using the webservice

## WSDL location

``` https://isdemm-food-data-adapter.herokuapp.com/fooddata/adapter?wsdl ```

##Objects

###Product

The *Product* object represents a product that can be acquired. It contains the following information accessible by the 
getter and setter methods: 
* *name*: the name of the product
* *brand*: the manufacturer of the product
* *kcal*: the calories per serving
* *serving_size_quantity*: the serving size
* *serving_size_unit*: the unit of the serving size
* *serving_weight*: the weight of a serving  

```
<complexType name="product">
    <attribute name="item_name" type="string" />
    <attribute name="brand_name" type="string" />
    <attribute name="nf_calories" type="double" />
    <attribute name="nf_serving_size_qty" type="double" />
    <attribute name="nf_serving_size_unit" type="string" />
    <attribute name="nf_serving_weight_grams" type="int" />
</complexType>
```

##Methods

```List<Product> getProducts(String search_phrase)```  
Searches the Nutritionix database for the term in the parameter *search_phrase* and returns a list of Products.