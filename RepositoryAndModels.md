[Home](Home.mdndex.php) / Repository And Models

## Repo and Models

_RoadsterBlog_ comes with a base repository and database connector by default. All logic regarding database transactions should extend the base `Repository` class.

Once your table is set up and its relevant data model components are created, you can use the repository to _add_, _remove_, _update_ and _get_ articles from your database.

Check out [Getting an article](GetArticle.mdhp) to find out how to make use of this to get data from the database

#### Creating a data model

In order to simplify the handling of data to and from the database, a data model is used.

Data models are classes which extend the base `Model` class, and contains properties to represent each column in the table. For example, If i created a table called _comments_ with
the following columns

|  Column | Data type | Description |
| ---- | --- | --- |
| id | int | Uniquely identifies the row|
| user | int | The id of the user |
| body | text | The content of the comment|
| ts   | timestamp | The time it was written |

I would need to create a data model in the `/support/models` folder called `CommentModel.php` ensuring that the newly-created model has properties representing each column in our table:

```php
class CommentModel extends Model
{
    public function IgnoreFieldsOnAdd()
    {
        // When adding to DB the values for these will be ignored
        return ["id","ts"];
    }

    public $id = null;
    public $user = 0;
    public $body = "";
    public $ts = null;
}
```

#### Creating a repository

Following with the scenario above regarding a comments table, I will need to create a repository in order to be able to fetch data from the database.

Repositories reside in the `/support/repository` folder, and should extend the base `Repository` class. Carrying on with the comment example, my `CommentRepository.php` file would look like this:

```php
Tools::DependsOn("/models/CommentModel.php");

class CommentRepository extends Repository
{

    function add($m)
    {
        return $this->_add("Comments",$m);
    }

    function remove($m)
    {
        return $this->_remove("Comments",$m);
    }

    function update($m)
    {
        return $this->_update("Comments",$m);
    }

    function get($id)
    {
        // get row by id and return
        $row = $this->db->BEGIN()->SELECT("*")->FROM("Comments")->WHERE([
            new NSParam('id',$id,'i')
        ])->GET_FIRST();

        // if row doesn't exist, return nothing
        if ($row === false) return null;

        // populate new model
        $m = new CommentModel();
        $m->loadValues($row);

        return $m;
    }
}
```

Once the _database-table_, _data-model_ and _repository_ are created, You need to link the repository to your `$ServiceProvider`. 
To do this, simply reference and initialize the repo in `/support/lib/NSServiceProvider.php`, and in the `index.php` file, add: 

```php
include_once $_SERVER['DOCUMENT_ROOT'] . "/support/repository/CommentRepository.php";
```


on a line before:

```php
// Create service provider
$ServiceProvider = new NSServiceProvider();
```

---

Now that this is done, you should be able to access and manipulate comments on the database using:
```php
$ServiceProvider->CommentRepository->add();
$ServiceProvider->CommentRepository->remove();
$ServiceProvider->CommentRepository->update();
// ...etc, passing the relevant parameters
```