[Home](Home.md) / Config

## Configuration

The _Roadster_ library can be configured and customized to meet your requirements. Database connection config
can be done by updating the `config.xml` file in the _support_ folder.


#### Database Config.xml options

| Config tag |  Details  |
|: --- :|: --- :|
| database.host | Database host Address |
| database.user | Database username |
| database.pass | Database password |
| database.name | Database name |
| database.port | Database connection port |


#### Web Server configuration

This library relies on `.htaccess` files to set the expected webserver behaviours.
Please ensure this file is on the root directory of your website.

For more information regarding Apache Web Server config with htaccess, visit http://www.htaccess-guide.com/

*NOTE: Updating this file can lead to unexpected behaviours. Please avoid touching unless you know what you are doing :)*