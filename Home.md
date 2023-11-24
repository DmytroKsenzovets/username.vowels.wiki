Welcome to the username.vowels wiki!

To add module you need to:
1) put main folder 'username.vowels' in /local/modules/ folder;
2) go to bitrix/admin/partner_modules.php and install module;
3) after install you need to go to devops/section/standard/ and Create input Webhook
    3.1 in for in method input select get.username.vowels (if it is not in list - clear cash of bitrix by using bitrix/admin/cache.php?lang=ru&tabControl_active_tab=fedit2)
    3.2 in scope it will be selected username.vowels by auto. If not - select it.
    3.3 save webhook to be able to test it. If you will not save it there will be problem in test like:
        {"error":"insufficient_scope","error_description":"The request requires higher privileges than provided by the webhook token"}
    3.4 if you will send request without params it will be error with says you need to add param in several ways: user_id, user_ID, userid, userID, id or ID.
4) to be able to use BX.ajax.runAction with this method you can open in you browser consol and send something like:
    BX.ajax.runAction('username:vowels.rest.controllers.usernamevowelscontroller.getUserNameVowels',
        {
            data: {
	        fields: {"userid":1
	    } 
        }
    });