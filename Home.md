# cqrs-react-router wiki

cqrs-react-router is a state management library following the CQRS and Event Sourcing patterns.

## what does it do?

This library provides an alternative to redux for managing your state in any application (it does not have to be attached to a react application, it will work with any front-end framework, although you will not get the benefits of the router).

## when should I use cqrs-react-router?

Redux provides Event Sourcing but does not provide seperate commands and actions. cqrs-react-router fully seperates command and query responsibilities.

## why is the react-router included?

A common pattern found in redux is the creation of containers, each of which will connect a component to the redux store. People have noticed that this means a lot of unnecessary boilerplate and there are multiple projects that give access to the children of a route (such as in react-router-redux) to save the developer time when trying to access their store. In this way, cqrs-react-router provides a replacement for both redux and react-router-redux, since you will be able to plug this library in and use it straight away without worrying how to pass your ApplicationService to components that are contained within a route. 