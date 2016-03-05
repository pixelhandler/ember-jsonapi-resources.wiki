## Introduction

The wiki section of this repo is a guide for using the ember-jsonapi-resources addon. The test application code is referenced as a practical example to using this lightweight data persistence library for an Ember.js App build with Ember CLI that communicates with an API following the JSON API 1.0 specification. 

- For general information see the [ember-jsonapi-resources.com](http://ember-jsonapi-resources.com) website
- For contributing to the project see the [README](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/README.md)
- [Motivations](Motivations) that led to this project
- And, for the backstory: [My Battle with Data Persistence in Ember Apps](http://pixelhandler.com/posts/my-battle-with-data-persistence-in-ember-apps)

## About the project

Ember JSONAPI Resources is a library for data persistence that is a stand-alone solution. Simply install the addon then use `ember generate resource <name>` to create the objects your application that will persist data to the API server which implements the [JSON API](http://jsonapi.org) 1.0 specification.

## Getting Started

Read up on the [JSON API format](http://jsonapi.org/format) before you get started with this addon. The concepts of a "resource" are leaned on heavily for the objects provided in this library.

The aim of this data persistence solution (for an Ember.js application) is to closely resemble the representation of your resource in JSON - both in the [Ember.js](http://emberjs.com) application and in the requests to your application server.

You will need a backend that implements the JSON API 1.0 specification. The [JSONAPI::Resources gem](https://github.com/cerebris/jsonapi-resources) is the inspiration for this project, and does a great job of bootstrapping an API server using [Ruby on Rails](http://rubyonrails.org).

## Base Prototypes

* [Resource](Resource)
* [Store Service](Store)
* [Resource Services](Services)
* [Adapter](Adapter)
* [Serializer](Serializer)
* [Cache Mixin](Cache)
* [Authorization Mixin](Authorization)
* [Fetch Mixin](Fetch)
* [Transforms Mixin](Transforms)

## Tools

* [Resource Generator](Generator)

## Configuration

* [Config](Config)

## Cookbooks

* [Creating a New Resource](Creating a New Resource)
* [Buffering Changes](Buffering Changes)
* [Custom HTTP Authorization](Customizing-your-Authorization-Header)
* [Singleton Resource](Singleton-Resource)
* [Enum Attributes](Enum Attributes)
* [Error Handling](Error Handling)