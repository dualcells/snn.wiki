# Users `sys_user` - ref_qal_01

## Question/Objective

- Can we use:
    1. One `sys_user` reference to select a User, Contact, or a Consumer user, and
    1. Refer to a choice field with a `sys_user` reference qualifier?

## Answer/Result

Yes. An advanced reference qualifier can refer to the value of a field to filter results. A choice of user class names can allow us to select User, Contact, or a Consumer user using one reference field, instead of one for each.

The [dictionary attributes](https://docs.servicenow.com/bundle/washingtondc-application-development/page/administer/reference-pages/concept/c_DictionaryAttributes.html) ['​ref_auto_completer', 'ref_ac_columns', '​ref_ac_columns_search'] provide auto completion for searching the display column and  the related columns specified in the attributes.

### Dictionary Entry

#### Attributes

``` text
ref_ac_columns=email;company;company.number;department,​ref_ac_columns_search=true,​ref_auto_completer=AJAXTableCompleter
```

#### Reference qualifier 

``` javascript
javascript:'active=true^web_service_access_only=false^sys_class_name=' + current.user_class
```
##### Choices

![Choices](images/users_refQual_04.png)

##### Caller is readonly until a class is selected

![None](images/users_refQual_00.png)

##### Filter shows only the *user* class

![User](images/users_refQual_01.png)

##### Filter shows only the *contact* class

![Contact](images/users_refQual_02.png)

##### Filter shows only the *consumer user* class

![Consumer user](images/users_refQual_03.png)