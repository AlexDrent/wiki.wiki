#### How to create a CSS file for Html on rails
* **Forces:** we need to know where and how to create a CSS file.
* **Solution:** all you need to do is add a CSS file to the 'app/assets/images' folder. and reference it to it in the head of an Html file you want it to apply to. 

Like this:<br> 
'<head>

  <%= stylesheet_link_tag 'index' %>
</head>'

