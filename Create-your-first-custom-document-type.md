In Neos CMS you can create content and document type. Let's start with a simple and common requirement for a website. The Homepage is a special page, it require a custom layout, so in Neos terminology it deserves a custom Node Type.

Neos store all your contents in a Content Repository, so you need to define the structure of the new content. You can check the file [NodeTypes.Home.yaml](https://github.com/ttreeagency/SwissConfederation.WebStarter/blob/master/Configuration/NodeTypes.Home.yaml) for an example of a custom document type for the Home page.

Let's read this small YAML file:

- ```Ttree.SwissConfederation.WebStarter:WebStarter:Home``` this is the fully qualified name of your new Node Type
  - The first part (```Ttree.SwissConfederation.WebStarter```) is the name of your package (your node type namespace)
  - The second part (```Home```) is the Node Type name