---
title: NES Fircroft
description: Timesheet System
date: 2023-03-01
jobDate: 2023-Feb - 2026-Sept
job: Contract Developer
role: [code, architecture, devops]
techs: [dotnet, csharp, Kubernetes, postgres, gitlab, github, pwsh]
projectUrl: https://nesfircroft.com
---

NESF provides services for Contractors to define time worked and expenses incurred with an approval process. Approved work is passed to another system for invoicing and payment.

Initially, maintenance and support for existing system while an internal team was created.
Written with c#, ioinc and couchdb/pouchdb, hosted on kubernetes.
Migrated from third-party consultancy, to ownership by NESF. Also moved from gitlab to github.

Many Contractors work in difficult locations with very intermittent/unreliable connectivity. The client apps were required to be offline first, with messages used to sync actions between backend and other participants.
Created framework for new version following an event streaming style. Messaging, queues, handlers, api's (k8s, c#, postgres, github).
Build app features, implementing handlers for user actions.
Services host blocks of handlers representing the various app modules, allowing each to be deployed for the resilience and load requirements of each module.

Frontend built with Dart/Flutter by another section of the dev team. Built for iOS, Android and Web. 
Collaborate with message definitions to capture user behaviours. Stored and forwarded in batches to backend api when connectivity is available.
Message batches also returned to front end communicating actions performed by other actors (ie contractors, approvers, support/admin, payments system)
Built the Dart messaging module so front end devs only needed to consider handlers and the pattern for defining messages.
Reworked the oauth module to handle both Azure B2C and standard OAuth.

Created services for integration with payments system. This system also provided definitions of Contractors, Approvers, and contract details (such as start/end dates, rates etc).
A significant portion of this part was in agreeing api surface area, and handling throughput limits and resiliency of that system.

Handled several several dotnet version updates. Along with updates required for CVEs. Build and test actions. Publishing container images for each service. Helm charts and associated parts for deploying product and dependencies to various kubernetes environments.
Collaborated with infrastructure/operations teams on hosting/network behaviour (k8s, DNS, gateway, Ingress etc).
Support for other developers, testers and production systems.
Collaborate with Infrastructure group to ensure k8s, gateway, firewall etc where sufficent/appropriate for needs.

dotnet 8/9/10 with aspnetcore, postgresql.
Hosted on Azure with kubernetes. 
Github actions, helm, operational systems.