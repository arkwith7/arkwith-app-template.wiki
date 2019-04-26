## Why do you need an Starter Template?

**Arkwith Starter Template for FullStact developer**

Recently, many developers are developing application programs using cloud computing environment and machine learning. This phenomenon is required to collect and analyze information scattered throughout the application program development, and through this process, You can write application programs that provide valuable knowledge and information to your customers, In order to provide application programs, we had to face the situation where we have to show results using various complex technologies.

In the past, the enterprise architecture was a development environment ecosystem led by a leading company focused on major components such as Java, .Net, Database, and Web Application server. But now it has been changed to an open source ecosystem with Linux as the leading open source, such as node.js, python, and react. The diversity of development technology choices has increased, but the knowledge required for discrimination has increased as to which one to choose. Also, it is increasingly complicated and the selection of suitable technology and development using it are becoming more and more difficult.

The important thing in application development is that the technology architecture and the development language which are adopted and applied to the target domain of the problem domain to be solved are easy to develop the demo application, so that the application for the target domain can be developed and there is no problem in the future operation It should be possible to quickly judge the situation in a relatively short time. And it will be even better if the development technology to be adopted and applied has good reusability and high development productivity so that the time required for development can be shortened to be able to serve customers.

It is necessary to solve these problems and suggest an alternative to the optimal method.

## What is the Arkwith Starter Template?

The Arkwith Application Starter Template is a collection of diverse and complex technical elements required to develop application programs for end users. Without a broad knowledge base, such as a technical architecture or development experience using multiple languages, it is easy to develop application programs with little technical knowledge of Python and JavaScript coding techniques.

Many companies have their own information systems and databases. There are also a variety of information and knowledge provided by public agencies and corporations on the Internet. The current trend is to integrate information and knowledge from these sources and provide API(Application Programming Interface) services to enable them to be used in various consumers. The API service mainly uses the Restfull API, which is a de facto standard. We need a framework or template that can produce an application program that reflects this trend and provides information and knowledge through various devices such as PC, Tablet, and Smart Phone. And it should be that technology and knowledge are integrated and easy to install and use. Arkwith Application Starter Templates are designed to meet these needs.

Conceptually, the area where information and knowledge to be served by the Restfull API is collected and managed is called Back-End. And the area where the end user can inquire and collect the knowledge and information from the back-end through the device such as the smart phone that he uses is called the front-end.

Arkwith Application Starter Template uses related modules such as Python Django and Django Rest Framework for back-end processing, which can be quickly and easily developed based on big data collection and analysis on the Internet, scientific technology calculation, algorithm implementation, machine learning and data information model. And the technology applied to Front-End uses React, Redux of Node.js ecosystem which has good reusability and development productivity based on JavaScript (ES5, ES6). This enables the reuse of screen components to implement new applications related to the user's screen, thereby ensuring development quality and shortening the time required. Mobile First, it is also integrated with Bootstrap, which is most widely used as HTML, CSS (Cascading Style Sheets), and JS (JavaScript) framework.

As an example application, Using Arkwith Application Starter Template, There is an interpreter application for voice and text chat, and CRUD (Create, Read, Update, Delete) sample application for input, modification and deletion for information processing.

## How can I use the Arkwith Starter Template?

### 1. Prerequisites

It is assumed that the Python 3 and Node.js development environments have already been installed.

### 2. Install the Arkwith Starter Template.

To use this Arkwith Application Starter Template, follow these steps:

```bash
    Clone it
    $ git clone https://github.com/arkwith7/arkwith-app-template.git

    Create a virtual env for this project
    $ cd arkwith-app-template
    $ pipenv install
    $ pipenv shell

    Configure the development and execution environment.
    $ cd ark-template
    $ pip install -r requirements.txt
    $ cd app-template/frontend
    $ npm install
    $ npm run start

    Move to app-template directory, upper directory of current frontend directory
    $ python manage.py runserver

```

### 3. Describe key components.(Directory structure.)

```bash
├── ark-template                      # The root directory cloned from github.
│   ├── ark-template                  # Root directory, you can rename it to anything you like.
│   │   ├── app-template              # Django project called app-template created using django-admin tool.
│   │   │   ├── app-template          # Django application called app-template in the project.
│   │   │   │   ├── settings.py       # Settings/configuration for this Django project.
│   │   │   │   ├── urls.py           # The URL declarations for this Django project
│   │   │   ├── backend               # Django application, the Restful API in server side Back-End area.
│   │   │   │   ├── api.py            # Define API views using our serializer class for our RESTful API
│   │   │   │   ├── endpoints.py      # Configure our urls using API views
│   │   │   │   ├── models.py         # Define our database models, which translates into database tables
│   │   │   │   ├── serializers.py    # Define Serializers that can be easily rendered as JSON.
│   │   │   │   ├── translator.py     # Python object that uses the NAVER translation API.
│   │   │   ├── frontend              # React application, frontend created by create-react-app.
│   │   │   │   ├── src               # Directory of program source file for React App.
│   │   │   │   │   ├── actions       # The actions directory that uses Redux
│   │   │   │   │   ├── components    # The components directory is a folder made up of React components.
│   │   │   │   │   ├── css           # Directory of CSS(Cascading Style Sheets) file
│   │   │   │   │   ├── lib           # Directory of libraries referenced by the React components
│   │   │   │   │   ├── reducers      # The reducer directory is a folder made up of reducers.
│   │   │   │   │   ├── App.js        # The main App JavaScript component
│   │   │   │   │   ├── index.css     # Define bootstrap and theme applied css files.
│   │   │   │   │   ├── index.js      # An entry into the App and also kicks off the registerServiceWorker.js.
│   │   │   ├── templates             # Template file directory such as html for Django project
│   │   │   ├── manage.py             # A command-line utility for Django project in various ways.
│   │   ├── requirements.txt          # A list of python module that need to be installed for this project.
└── └── README.md                     # A readme file that describes this project in github.
```

### 4. How to develop new application program using Arkwith Starter Template.

Here we describe only simple concepts, and detailed development methods are introduced through other blogs.

#### 4-1. Back-end Development

Backend development is based on a data model. First, add a model, create a serializer using this model, create an API for the model, and register it in the Django Rest Framework router.

#### 4-2. Front-end development

The API implemented at the Back-end is implemented by connecting to the Front-end using React, redux and redux-thunk. First, create the React Component, and then create the Redux Action and Reducer.
