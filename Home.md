<div align="center">
<b>HELLO USER</b><br>
Welcome to VFormOOPAPI's Wiki!!, <br>
We will show you how to use it
</div>

## What is this?
- This is a menu virion created and developed by [VennDev](https://github.com/VennDev)
- It is similar to `FormAPI` in that there are *3 types* of menus, which are:
> - [Normal Menu](https://github.com/VennDev/VFormOOPAPI/wiki/Normal-Form)
> - [Custom Menu](https://github.com/VennDev/VFormOOPAPI/wiki/Custom-Form)
> - [Modal Menu](https://github.com/VennDev/VFormOOPAPI/wiki/Modal-Form)
- And of course, each type will have different roles and uses, click on each type to learn how it operates or you can see [how to create custom menu at config](https://github.com/VennDev/VFormOOPAPI/wiki/Create-a-quick-feature-in-Config.yml)

## Code in onEnable()
```php
...
use venndev\vformoopapi\VFormLoader;

public function onEnable() : void{
 VFormLoader::init($this);
}
```
- Note: if you do not add `VFormLoader::init($this)` to `onEnable()` then your chance of failure is up to _**99.99%**_
- In the latest version of VFormOOPAPI, you need to use `YourClass::getInstance($player)->sendForm()` instead of `YourClass::send($player)`

## Example
### YourFile.php
```php
use venndev\vformoopapi\Form;
use venndev\vformoopapi\utils\TypeForm;
....

#[VForm(
  title: "Your Title",
  type: TypeForm::NORMAL_FORM
)]
class YourFile extends Form{
  use SingletonTrait;
  public function __construct(Player $player){
   parent::__construct($player);
  }
  //Your code in here...
}
```

### YourCommandFile.php
```php
use YourFile;

class YourCommandFile {
  //Your code...
  public function execute(CommandSender $sender, string $label, array $args){
   if($sender instanceof Player){
      YourFile::getInstance($player)->sendForm();
   }
  }
}
```