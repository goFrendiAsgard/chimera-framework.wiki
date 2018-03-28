Chimera-Framework is a language agnostic framework for standalone and distributed computing. Chimera-Framework is written in `Node.Js`. As a component based software engineering framework, Chimera-Framework allows you to orchestrate several components to achieve a greater goal. The components can be written in any programming language. Executable binary file can also act as component.

You can use [CHIML](https://github.com/goFrendiAsgard/chimera-framework/wiki/CHIML) in order to orchestrate the process. CHIML is a superset of YAML which is also a superset of JSON.

# Why Chimera-Framework?

* __Programming Language Diversity:__ Some programming language are good at machine learning. Some others are good at statistics or web development. Creating a website with some machine-learning/statistics feature by using only either R or PHP will lead you to a `soon-to-be-regret` decision. Chimera-Framework solve this by let you choose the best programming language for each task.

* __CLI Support in Most Programming Language:__ Most programming language supporting command line interface. So, rather than inventing a new bridging interface, Chimera-Framework simply use these already-popular-and-common interfaces (like JSON and CLI). Thus, you don't need to learn something new in order to write your components.

* __Technology Migration in Tight Deadline is Painful:__ In software development, there is one single hell named `vendor-lock`. It is a situation when you have build a software that depend on a particular set of technology. And to make it worse, some frameworks (or even programming languages) can suddenly fade away from the market (like netware and symbian). Chimera-Framework help you prevent this by let you develop component-based software. So, if your components suddenly doesn't work due to deprecation or anything, you can just simply drop in a new replacement without any need to rewrite the entire software.

# Dependencies

* `Node.Js`
* `npm`
* `Interpreters/Compilers, depend on programming language you use.`

# Installation

* __Using npm:__ 
 
  This method is recommended for normal users:

  ```sh
  npm install --global chimera-framework
  ```

* __Using git:__ 

  This method is recommended for framework testers/developers/contributors:

  ```sh
  npm install --global standard nyc newman
  git clone git@github.com:goFrendiAsgard/chimera-framework.git
  cd chimera-framework
  npm install --global
  npm link
  ```

# Upgrade

* __Using npm:__

  ```
  npm update --global chimera-framework
  ```

* __Using git:__

  ```sh
  cd chimera-framework
  git pull origin master
  npm install --global
  npm link
  ```

# Testing

* Install mocha and chain by invoking `npm install mocha chai`
* Install g++ by invoking `apt-get install g++`
* Install mongodb by invoking `apt-get install mongodb` and run the service by infoking `sudo service mongodb start`
* Perform `npm test`

# Getting Started

The brief introduction of Chimera-Framework usage is presented [here](https://github.com/goFrendiAsgard/chimera-framework/wiki/Getting-Started)

Chimera-Framework can be used for

* [Stand alone computing](https://github.com/goFrendiAsgard/chimera-framework/wiki/Getting-Started#stand-alone-computing)
* [Distributed computing](https://github.com/goFrendiAsgard/chimera-framework/wiki/Getting-Started#distributed-computing)
* [Creating simple web application](https://github.com/goFrendiAsgard/chimera-framework/wiki/Getting-Started#web-app)
* [Content Management System (CMS)](https://github.com/goFrendiAsgard/chimera-framework/wiki/Content-Management-System-(CMS))

In order to use Chimera-Framework, you need to write a `CHIML script`. CHIML is a simple superset of YAML. The sepecification of CHIML script is presented [here](https://github.com/goFrendiAsgard/chimera-framework/wiki/CHIML)

# API

Chimera-Framework has several API. The API are accessible from any Node.Js programs. To use the API, you need to add this to your Node.Js application:

```javascript
const chimera = require('chimera-framework')
```

The list of available API is available [here](https://github.com/goFrendiAsgard/chimera-framework/wiki/API)

# Content Management System (CMS) 

Sometime you need a more sophisticated web application. Something similar to `wordpress` or `drupal`. You need your users to be able to write their own content in a simple way. In that case, you can cast

```bash
chimera-init-cms <your-project-name>
```

The command will let you have a CMS boilerplate, which is a Chimera-Framework web application with a lot of additional features like a `CCK` (Content Construction Kit)

More information about CMS features can be found [here](https://github.com/goFrendiAsgard/chimera-framework/wiki/Content-Management-System-(CMS))

# FAQ (Frequently Asked Question)

Have some questions?  Open an [issue](https://github.com/goFrendiAsgard/chimera-framework/issues) or click the [FAQ](https://github.com/goFrendiAsgard/chimera-framework/wiki/FAQ).

# Citation
If you publish any article related to Chimera-Framework, please cite our paper on [http://ieeexplore.ieee.org/document/8320654/](http://ieeexplore.ieee.org/document/8320654/)