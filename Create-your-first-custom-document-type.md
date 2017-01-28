In Neos CMS you can create content and document type. Let's start with a simple and common requirement for a website. The Homepage is a special page, it require a custom layout, so in Neos terminology it deserves a custom Node Type.

Neos store all your contents in a Content Repository, so you need to define the structure of the new content. You can check the file [NodeTypes.Home.yaml](https://github.com/ttreeagency/SwissConfederation.WebStarter/blob/master/Configuration/NodeTypes.Home.yaml) for an example of a custom document type for the Home page.

Let's read this small YAML file:

- ```Ttree.SwissConfederation.WebStarter:WebStarter:Home``` this is the fully qualified name of your new Node Type
  - The first part (```Ttree.SwissConfederation.WebStarter```) is the name of your package (your node type namespace)
  - The second part (```Home```) is the Node Type name
- A node type can inherit from one or more other Node Type, you can configure this in ```superTypes``` section.
- You can define ```constraints```, to limit the type of Node that can be created bellow you new Node Type, but let's discuss this in details in an other articles.
- The ```ui``` section define how the Node Type will show up in the Neos UI (label, icon, ...). The magic keyword ```i18n``` connect your configuration to the Neos UI localization feature. By convention you need to create one XLIFF file per Node Type, check [Home.xlf](https://github.com/ttreeagency/SwissConfederation.WebStarter/blob/master/Resources/Private/Translations/en/NodeTypes/Home.xlf)

## Links

[More details about the NodeType configuration in the official documentation](http://neos.readthedocs.io/en/stable/CreatingASite/NodeTypes/NodeTypeDefinition.html)