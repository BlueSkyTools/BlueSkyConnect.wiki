To make it convenient to check this Wiki and such you can add a navigation button in the Admin page of your BlueSky instance to take you back to this canonical repo (as per the illustration below).

<img src="https://raw.githubusercontent.com/precursorca/BlueSky/master/images/GitHub_Repo_button.png" width=75% height=75%>

1) ssh into your Docker Droplet

2) `nano /usr/local/bin/BlueSky/Server/html/hooks/agent-links.php`

3) copy the following into the end of that file:

`<ul class="nav navbar-nav">`

`  <a href="https://github.com/BlueSkyTools/BlueSkyConnect" class="btn btn-info navbar-btn visible-sm visible-md visible-lg"><i class="glyphicon glyphicon-info-sign"></i> Github Repo</a>`

`  <a href="https://github.com/BlueSkyTools/BlueSkyConnect" class="visible-xs btn btn-info navbar-btn btn-lg"><i class="glyphicon glyphicon-info-sign"></i> Github Repo</a>`


`</ul>`

4) Write Out - Control O to save the file.