# Silverstripe permission provider module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-permission_provider.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-permission_provider)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-permission_provider/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-permission_provider/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-permission_provider/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-permission_provider?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/permission_provider/version)](https://packagist.org/packages/sunnysideup/permission_provider)
[![License](https://poser.pugx.org/sunnysideup/permission_provider/license)](https://packagist.org/packages/sunnysideup/permission_provider)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/permission_provider/d/monthly)](https://packagist.org/packages/sunnysideup/permission_provider)


## TL;DR

### Example

The following code snippet creates a Group
with a default member

We use a Research Member as an example below:

```php
$group = PermissionProviderFactory::inst()
    // required
    ->setGroupName('Research Managers') // optional

    // optionals
    ->setEmail('a@b.com') // option
    ->setFirstName('Research') // optional
    ->setSurname('Manager') // optional
    ->setPassword('change-on-next-login-123') // optional
    ->addRandomPassword() // optional
    ->setReplaceExistingPassword(false) // optional
    ->setCode('research-managers') // optional - IMPORTANT - DO NOT USE UNDERSCORES
    ->addMergeCode('research_managers_old') // optional
    ->addMergeCodes(['research_managers_old_also', ]) // optional
    ->setPermissionCode('CMS_ACCESS_RESEARCH_ADMIN') // optional
    ->setRoleTitle('Research Manager Privileges') // optional
    ->addRoleTitle('SomeOther Role') // optional
    ->addRoleTitles(['Some Other Role Also',]) // optional
    ->setPermissionArray(['CMS_ACCESS_ResearchAdmin'])
    ->CreateGroupAndMember();
    // ->CreateDefaultMember();
    // ->CreateGroup();
    // ->AddMemberToGroup($member);
```

OR

```php
$member = PermissionProviderFactory::inst()
    ->setGroupName('Research Managers') // required
    ->setFirstName('Research') // optional
    ->setSurname('Manager') // optional
    ->setPassword('change-on-next-login-123') // optional
    ->addRandomPassword() // optional
    ->setReplaceExistingPassword(false) // optional    
    ->CreateDefaultMember();
```

OR

```php
$group = PermissionProviderFactory::inst()
    ->setGroupName('Research Managers')
    ->CreateGroup();

```

OR

```php
$member = Member::get_one();
PermissionProviderFactory::inst()
    ->setGroupName('Research Managers') // required
    ->AddMemberToGroup($member);

```

#### setting up access rules for a specific DataObject

```php

use SilverStripe\Security\PermissionProvider;
use Sunnysideup\PermissionProvider\Extensions\GenericCanMethodExtension;

class MyDataObject extends DataObject implements PermissionProvider
{
    /**
     * This adds the basic canMethods
     */
    private static array $extensions = [
        GenericCanMethodExtension::class,
    ];

    private static $table_name = 'MyDataObject';
        
    /**
     * implements PermissionProvider to ensure all permissions are added.
     */
    public function providePermissions()
    {
        return $this->providePermissionsHelper();
    }

    ##########################
    // HIGHLY RECOMMENDED
    ##########################

    /**
     * This method ensures that classe that extend MyDataObject fall
     * under the same permission code.
     */
    public function getPermissionCodeClassNameForThisClass() : string
    {
        return self::class;
    }

    ##########################
    // the following code is ALL OPTIONAL EXTRAS....
    ##########################

    /**
     * This can be anything relating to Members or Owners
     * Just here as an example.
     */
    private static $has_many = [
        'Members' => Member::class,
        'Owners' => Member::class,
    ];

    /**
     * only implement this if you like this to be added. not required!
     */
    protected function MembersForPermissionCheck(): DataList
    {
        return $this->Members();
    }

    /**
     * only implement this if you like this to be added. not required!
     */
    protected function OwnersForPermissionCheck(): DataList
    {
        return $this->Owners();
    }

    /**
     * ensure group, permission and role is created.
     */
    public function requireDefaultRecords()
    {
        parent::requireDefaultRecords();
        $group = PermissionProviderFactory::inst()
            ->setGroupName('Research Managers') // required
            ->setPermissionCode('CMS_ACCESS_RESEARCH_ADMIN') // optional
            ->setRoleTitle('Research Manager Privileges') // optional
            ->setPermissionArray(
                [
                    'UNIQUE_CAN_CREATE',
                    'UNIQUE_CAN_VIEW',
                    // etc....
                ]
            )
            ->CreateGroupAndMember();
            // ->CreateDefaultMember();
            // ->CreateGroup();
            // ->AddMemberToGroup($member);

    }
}
```

For ModelAdmins you can do something like this:

```php
use SilverStripe\Admin\ModelAdmin;
use SilverStripe\Security\PermissionProvider;

class ProductAdmin extends ModelAdmin implements PermissionProvider
{
    private static $managed_models = [
        Product::class,
    ];

    private static $url_segment = 'products';
    private static $menu_title = 'Products';

    // 1. Restrict access to users with this specific permission code
    private static $required_permission_codes = 'CMS_ACCESS_ProductAdmin';

    // 2. Register the permission so it appears in the Security/Roles UI
    public function providePermissions()
    {
        return [
            'CMS_ACCESS_ProductAdmin' => [
                'name' => 'Access to Products Admin',
                'category' => 'CMS Access',
                'help' => 'Allow user to access the Products section in the CMS.'
            ]
        ];
    }
}

```


Once this is set up you can then grant access for a specific group like this:

```php
$group = PermissionProviderFactory::inst()
    ->setGroupName('Research Managers') // required
    ->setPermissionCode('CMS_ACCESS_RESEARCH_ADMIN') // optional
    ->setRoleTitle('Research Manager Privileges') // optional
    ->setPermissionArray(
        [
            'UNIQUE_CAN_CREATE',
            'UNIQUE_CAN_VIEW',
            // etc....
        ]
    )
    ->CreateGroupAndMember();
    // ->CreateDefaultMember();
    // ->CreateGroup();
    // ->AddMemberToGroup($member);

```


#### advanced permissions

Sometimes you have a data object that in general can not be `CRUDeted` by a group of some sort, but there may be exceptions (e.g. the specific member can edit their own record). For this you can implement the following methods on your DataObject:

```php

    /**
     * only implement this if you like this to be added. not required!
     */
    protected function MembersForPermissionCheck(): DataList
    {
        return $this->Members();
    }

    /**
     * only implement this if you like this to be added. not required!
     */
    protected function OwnersForPermissionCheck(): DataList
    {
        return $this->Owners();
    }
```

If the current user is in these datalists then they will have additional priviledges to edit the record at hand. 


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/permission_provider
```

### Configuration



In the `_config` folder you will find the `permission_provider.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `permission_provider.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
