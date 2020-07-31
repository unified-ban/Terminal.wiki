Through this filter it is possible to **ban some words** from your Telegram group.

## Behavior
When a user (not admin) sends one of the banned words, the bot deletes the message.

## Permissions
* User should be admin group

## Trust factor
This filter **do not** impact user Trust factor.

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