![Class diagram](https://github.com/srijitravi94/Bon-Appetit/blob/master/public/images/Bon%20Appetit.png)


<h1>DESCRIPTION</h1>

In a world of new restaurants popping up everyday, everyone in this world wants the best. Restaurants today is a huge business. Less emphasis is given for the quality of the food and their reviews. To counteract this, we need a website that not just rates a restaurant based on quality and experience but majorly on food. Amidst all the websites that help in finding the right restaurants, Bon Appètit takes this to a more efficient level of searching by helping the user not just find a good restaurant, but also interact with fellow searchers and identify how each restaurant is rated by the renowned food critics and chef as this is the right way to judge food.
 
<h1>DIAGRAM EXPLANATION</h1>
<li>A person can either be an user or connoisseur with username, password and all other credentials. A normal user can be upgraded to a connoisseur by an admin approval.</li>
<li>A user can follow many users and connoisseurs and a user can be followed by many users and connoisseurs. Similarly it’s applicable for  connoisseurs, thus providing many to many relationship.</li>
<li>Both connoisseur and a normal user can review, rate and like a restaurant. Connoisseur’s reviews are special and will be highlighted.</li>
<li>This gives a many to many relationship. A person can review, rate or like many restaurants and a restaurant can be reviewed, rated and liked by many users.</li>
<li>A user or connoisseur can review and rate the restaurant only once, thus giving an one to one relationship.
The domains are collections, restaurants and locations. Each collection have many restaurants and each location have many collections. A group of similar restaurants are grouped under collections.</li>
<li>A restaurant, collection or a person can be uniquely identified by their ID.</li>
