This page explains about dependencies in general and Python3 virtual environments.
-t external code to work.

## Installing Dependencies (Pip3)
To install dependencies we can use different methods, depending on the status of the code we are working with, we will need the first method or the second.

### Manual Install
Dependencies in this method are handled manually, if our project is new it's the correct method, if not, will lead to a *dependency hell*

```bash
pip3 install <dependency>
```

### Predefined Install
In this method dependencies are handled *semi-automatically*, this means you will need a file that tells **pip3** what are the dependencies and results in higher predictability as well as reduced human error.

```bash
pip3 install -e .
```

### Important Notes
Remember to replace `<dependency>` with the actual dependency of your code.