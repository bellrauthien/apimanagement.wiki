The objective of this Wiki is to document the different features of some API Management Solutions. This will be updated and mantained by the REAL members (Red Expert Alliance).

# Common features

The common features of an API Management Platform are the following:

* API Manager
* API Portal
* API Gateway
* API Design Tool
* API Catalog (internal and external)
* Access Manager (internal and external)
* Applications Manager
* Analytics and Monitoring
* Reporting
* Mock Server

# What Forrester says

![API Management Solutions - Forrester Q4 2018](https://wso2.cachefly.net/wso2/sites/all/forrester-cdn/images/forrester-report-q4-2018-landing-graph.svg)

# What Gartner says

## Magic Cuadrant

![Gartner Magic Quadrant for Full Life Cycle API Management (2018)](https://pbs.twimg.com/media/DcSPi5EV4AAkNGq.jpg)

## Reviews

![image](https://user-images.githubusercontent.com/24555765/54379885-ec294880-464f-11e9-8335-c7e739284771.png)

# Notations

There are multiple options to describe, document and model APIs. The most common are:

* RAML - modeling language
* Open API (Swagger) - document and description language
* API Blueprint - document and description language

## Comparison

| Platform                    | RAML  | Open API  | API Blueprint  |
| --------------------------  | ------| ----------| ---------------|
| Oracle API Platform (Apiary)|       |     X     |        X       |
| MuleSoft Anypoint Platform  |   X   |     X     |                |
| Google Apigee               |       |     X     |                |

# Deployment strategies

For this kind of solutions, there are basically these three types of deployment:

* Cloud
* Hybrid
* On-Premise

## Comparison

M: Managers (Application and API Managers)

G: Gateway


| Platform                    | Cloud | Hybrid | On Premise  |
| --------------------------  | ------| -------| ------------|
| Oracle API Platform         |  M-G  |    G   |     G       |
| MuleSoft Anypoint Platform  |  M-G  |  M-G   |     M-G     |
| Google Apigee               |  M-G  |  M-G   |     G       |

# Features

Features listed above comparison for each solution.

## Comparison

| Feature                                    | MuleSoft                     | Apigee             | Oracle                |
| -----------------------------------------  | ---------------------------- | ------------------ | --------------------- |
| API Manager                                | Management Center            | Edge               | API Manager           |
| API Portal                                 | Exchange and Public Portals  | Edge Portals       | API Developers Portal |
| API Gateway                                | API Manager                  | Edge Microgateway  | API Developers Portal |
| API Design Tool                            | Design Center and Studio     | Edge Develop       | Apiary                |
| API Catalog (internal and external)        | Exchange and Public Portals  | Edge Publish       |                       |
| Access Manager (internal and external)     | Access Management            | API Services BaaS  | Through Oracle IDCS   |
| Applications Manager                       | Runtime Manager              | Edge Publish       | API Manager           |
| Analytics and Monitoring                   | Management Center            | Edge Analyze       | API Manager           |
| Reporting                                  | Custom Dashboards and Alerts | Edge Analyze       |                       |
| Mock Server                                | Built-in mock server         | Through API Studio | Through Apiary        |

# Rating

Here is the rating (according to our point of view and developer experience) of each platform.

## Comparison

| Feature                                    | MuleSoft | Apigee | Oracle |
| -----------------------------------------  | -------- | ------ | ------ |
| API Manager                                | *****    | *****  | ****   |
| API Portal                                 | *****    | ***    | ****   |
| API Gateway                                | ****     | ***    | ***    |
| API Design Tool                            | *****    | *****  | ****   |
| API Catalog (internal and external)        | *****    | ***    | ***    |
| Access Manager (internal and external)     | ***      | ****   | ****   |
| Applications Manager                       | ****     | *****  |        |
| Analytics and Monitoring                   | ****     | *****  | ****   |
| Reporting                                  | *****    | ****   | ***    |
| Mock Server                                | *****    | **     | ****   |

# Deployment time

Time to provision one instance of each solution into the cloud.

## Comparison

| Solution | Time                                                        |
| -------- | ----------------------------------------------------------- |
| MuleSoft | Less than 01 minute to have it up and running in the cloud. |
| APigee   | Less than 01 minute to have it up and running in the cloud. |
| Oracle   | It takes some time to provision your account, and then the Gateway deployment, will take a while. It is actually very error prone. |

# iPaaS?

The solution has iPaaS capabilities (integration flows).

## Comparison

| Solution | iPaaS (integration flows) |
| -------- | ------------------------- |
| MuleSoft | X                         |
| APigee   |                           |
| Oracle   |                           |

# Architecture

How the solutions are deployed and which technology is used.

## Comparison

| Solution | Technology                            |
| -------- | ------------------------------------- |
| MuleSoft | Container and K8s ready               |
| APigee   | Container and K8s ready               |
| Oracle   | The gateway relies on WebLogic        |

# Quoting

Quoting experience in Latam market.

| Solution | Quoting                                                            |
| -------- | --------------------------------------------------------------------- |
| MuleSoft | There is no local partners that can truly quote. It's a hard job.     |
| APigee   | Price lists are not public, a large spreadsheet should be fullfilled. |
| Oracle   | Price lists are public. Oracle sales team is always available.        |