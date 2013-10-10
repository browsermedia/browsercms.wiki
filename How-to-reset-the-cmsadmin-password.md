## Start the Rails console:
```  
rails console
```

## Change the password:

In the console run the following:

```
Cms::User.change_password('cmsadmin', 'PassTemp')
```

## Exit the console

```
quit
```