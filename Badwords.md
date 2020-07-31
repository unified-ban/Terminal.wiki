Through this filter it is possible to **ban some words** from your Telegram group.

## Behavior
When a user (not admin) sends one of the banned words, the message is deleted.

## Permissions
* User should be admin group

## Syntax
```
/bad {record_name} {words space separated}
```

* **{record_name}it is the name of the set of words we are about to ban
* **{words space separated} are the words we want to ban (one or more than one) separated by a space

## Usage
```
/bad MyBadWords sell account paypal
```