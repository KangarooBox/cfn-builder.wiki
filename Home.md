## Welcome
The idea behind this project is to create a small number of JSON & Handlebars (.hbs) files (aka Blueprints) that can be compiled into a larger number of CFN templates.  Each project has multiple JSON files describing a particular environment (i.e. Prod, QA, Dev) which is then compiled against a general blueprint which results in a CloudFormation template that can be executed.

## Getting Started
The easiest way to get started with cfn-builder is to clone the example project:
1. Install cfn-builder: ``npm install -g cfn-builder``
1. Clone the example project: ``git clone https://github.com/KangarooBox/cfn-builder-example.git``
1. CD into the new project: ``cd cfn-builder-example``

You are now ready to build your first CFN template.
1. ``cfn-build`` - builds all of your templates
1. ``cfn-watch`` - automatically build your templates whenever they change