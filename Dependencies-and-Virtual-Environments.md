This page explains about dependencies in general and Python3 virtual environments.

**Note: Remember that using other package managers different than Python3 Pip, will mean that the specific steps shown in this page are different to the actual steps you will need to do.**

## Dependencies
The dependencies are code featured in other projects, in this case our project depends on that external code to work.

### Installing Dependencies (Pip3)
To install dependencies we can use different methods, depending on the status of the code we are working with, we will need the first method or the second.

#### Manual Install
Dependencies in this method are handled manually, if our project is new it's the correct method, if not, will lead to a *dependency hell*

```bash
pip3 install <dependency>
```

**Remember to replace** `<dependency>` **with the actual dependency of your code**