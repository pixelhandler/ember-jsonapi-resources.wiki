## Introduction

The wiki section of this repo is a guide for using the ember-jsonapi-resources addon. The test application code is referenced as a practical example to using this lightweight data persistence library for an Ember.js App build with Ember CLI that communicates with an API following the JSON API 1.0 specification. 

For general info about the project see the [README](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/README.md)

## About the project

Ember JSONAPI Resources is a library for data persistence that is a stand-alone solution. Simply install the addon then use `ember generate resource name` to create the objects your app needs persist date to a backend that implement the [JSON API](http://jsonapi.org) 1.0 specification.

## Getting Started

You will need a backend that implements the 1.0 spec. The [JSONAPI::Resources gem](https://github.com/cerebris/jsonapi-resources) is the inspiration for this project and does a great job of bootstrapping a backend using [Ruby on Rails](http://rubyonrails.org).

Read up on the [JSON API format](http://jsonapi.org/format) before you get started with this addon. The concepts of a "resource" are leaned on heavily for the objects provided in this library for an Ember.js data persistence solution.

## Base Prototypes

* [Resource](Resource)
* [Store Service](Store)
* [Resource Services](Services)
* [Adapter](Adapter)
* [Serializer](Serializer)
* [Cache Mixin](Cache)

## Tools

* [Resource Generator](Generator)

## Configuration

* [Config](Config)