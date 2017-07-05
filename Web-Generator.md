# Web Generator Tool


## Site Info JSON

In the root of the object:
  * ```content_root``` defines where the content files begin
  * ```deploy``` where to write the output
  * ```entries``` the root-level entries

Types of entries:
  * ```separator``` Create a dividing line in the tree
  * ```copy```    Copy the file from the content directory to the deploy directory
    * copy: name of file to copy
  * ```copyDir``` Copy the directory and files from the content to the deploy
    * copyDir: name of directory to copy
  * ```mark```    Process the markup and make an HTML file in the deploy
    * mark: name of the markup input file
    * out: name of the output HTML file
  * ```dir```     Create a directory in the deploy and process its entries (recursively)
    * dir: name of directory in the deployment
    * nav: name of the directory in the HTML (spaces are allowed)
    * entries: array of entries to process in the directory

```js
{
	
    "content_root" : "content/",
    "deploy_root"  : "deploy/",
	
    "entries": [
        {"mark": "index.mark",   "out": "index.html"},	     
        {"copy": "Arch.jpg"},	     		     
        {"copyDir": "js"},
        {"copyDir": "css"},
        {"copyDir": "img"},	
	     
        {"dir": "Arcade", "nav": "Arcade", "entries": [
            {"mark": "Arcade.mark", "out": "index.html"},
            {"copy": "Arcade.jpg"},	         	         
            {"dir": "SpaceInvaders", "nav": "Space Invaders", "entries": [
                {"mark": "SpaceInvaders.mark", "out": "index.html"},
                {"copy": "SpaceInvaders.jpg"}]
            }]
        }
    ]
}

```