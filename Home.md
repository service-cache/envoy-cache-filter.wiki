# Overview

Envoy-Cache-Filter is an envoy filter that let envoy support caching for services in an Istio-enabled Kubernetes cluster.

> Caution: for now, only the services that are accessible via HTTP protocol are supported to use this cache function. In future, we may want to add gRPC support.

There are 3 components working together to enable a service to be cacheable:

```
    ‚---------------------------------.
    |  POD                            |
    |   ,-------------------------.   |
    |   |  Envoy                  |   |
    |   |  ,--------------------. |   |         ‚-----------------------.
    |   |  | Envoy-Cache-Filter |-|---|-------->|     3rdparty cache    |
    |   |  ‛--------------------’ |   |         | (cache HTTP response) |
    |   ‛-----------|-------------’   |         `-----------------------´
    `---------------|-----------------´
                    |
                    V
        ‚------------------------.
        |      ServiceCache      |
        | (cache configurations) |
        `------------------------´
```

## Envoy-Cache-Filter

The envoy filter that we will describe in this page.

## A third-party memory-cache system

You can use Redis or other memory-cache system to cache the HTTP responses.

## ServiceCache custom resource

_ServiceCache_ is used to define what service and its resources are to be cached. See [Service-Cache-Operator](https://github.com/service-cache/service-cache-operator/wiki) for more details.

# How Envoy-Cache-Filter works

In this section, we will explain how the envoy-cache-filter works.

## Sync and get caching configurations

The configurations of what services to be cached are stored in _ServiceCache_ custom resource. So Envoy-Cache-Filter needs to get the configurations from _ServiceCache_ resource, and ensure the configurations up-to-date.

TODO: watch ServiceCache to get the events in order to keep local configuration up to date.

## Intercept the requests

The Envoy-Cache-Filter intercepts an HTTP request.

The picture illustrate the process:

```
        ‚-------------------.
    ‚-> |       Client      | <-----------------------.
    |   `-------------------´                         |
    |             |                                   |
    |             |                                   |
    |             ▽                                   |
    |   ‚-------------------.                         |
    |   |   a http request  |                         |
    |   `-------------------´                         |
    |             |                                   |
    |             |                               response
    |             ▽                                   |
    |   ‚--------------------.                        |
    |   | Envoy-Cache-Filter | ---------.             |
    |   `--------------------´          |             |
    |             |                     ▽             |
    |             |             ‚--------------.      |
    |            / \            | ServiceCache |      |
    |           /   \           `--------------´      |
    |          / Is  \                                |
    |         /service\                     ‚--------------------.
    |         \cacheab/ ------- No -------> | the target service |
    |          \ -le?/                      `--------------------´
    |           \   /
    |            \ /
    |             |
 response         |
    |            Yes
    |             |
    |             ▽
‚---------------------.
|    3rdparty Cache   |
|  (cached response)  |
`---------------------´
```

If this HTTP request is going to access the resource that is capable of caching, the Envoy-Cache-Filter finds the cacheable data from cache and return it directly.

Otherwise, if Envoy-Cache-Filter doesn't find the cached data in cache system, Envoy-Cache-Filter fetches the response from service and caches it.

If the HTTP request is not going to access a cacheable resource, Envoy-Cache-Filter forwards the request to the target service.