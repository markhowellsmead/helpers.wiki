## Force-deregister all Service Workers
```javascript
navigator.serviceWorker.getRegistrations().then(registrations => {
    for(let registration of registrations) {
        registration.unregister();
    }
});
```