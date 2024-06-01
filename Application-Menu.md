# Application Menu `sys_app_application`

## Objective

You've created a table or other type of object that you need/want to access quickly. In the following example, we are creating a menu and module for a list view of a table.

### Steps

1. Create an Application menu,
    1. **Application navigator** > **All** > `sys_app_application.list`,
    1. Specify a title,
    1. Specify an order,
    1. Add roles (personal recommendation to use scoped roles),
    1. Click *Submit*
1. Create at least one application module
    1. `If` you have just submitted a menu in the step above:
        1. `Then` click **New** in the Module related list, 
        1. `Else` **Application navigator** > **All** > `sys_app_module.list`
    1. Specify a title,
    1. Specify an order,
    1. Add a hint (personal recommendation as it is displayed on mouseover),
    1. Add roles (personal recommendation to use scoped roles),
    1. Select the *List of Records* link type,
    1. Select the desired table,
    1. Click *Submit*


#### Examples

**Application menu**

![Application menu](images/appMenu_00.png)

**Application module**

![Application module](images/appMenu_01.png)

![Application module](images/appMenu_02.png)

**End result**

![Application menu](images/appMenu_03.png)