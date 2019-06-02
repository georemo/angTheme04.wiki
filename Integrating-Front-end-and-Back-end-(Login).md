2nd June 2019:<br>
login front end:<br>
1.new includes based on rapido template:<br>
    `"assets/plugins/jquery.transit/jquery.transit.js"`<br>
    `<!-- start: JAVASCRIPTS REQUIRED FOR THIS PAGE ONLY -->`<br>
	`"assets/plugins/jquery-validation/dist/jquery.validate.min.js"`<br>
	`"assets/js/login.js"`<br>

2. create componet @ /src/app/skin01/views/login/login.component.ts
3. create service @  /src/app/services/server.service.ts
    - this will be the ajax interface for commuicating with backend

CORS issue:<br>
solution:<br>
angular:<br>
angular proxy: https://github.com/angular/angular-cli/blob/master/docs/documentation/stories/proxy.md <br>
laravel:<br>
https://github.com/barryvdh/laravel-cors <br>

Request format:<br>
`{`
	`"ctx":"Sys",`
	`"m":"User",`
	`"c":"UserController",`
	`"a":"Login",`
	`"dat":{"username":"karl","password":"secret"},`
	`"args":null`
`}`

Response format:<br>
`{`
    `"app_state": {`
        `"success": 1,`
        `"error": {`
            `"message": "welcome",`
            `"error_code": 1`
        `},`
        `"sess": {`
            `"cd_token": "pBLDUbatc79U6fCz0BfDNmwmgPlCkJsqgvKtAKcp",`
            `"jwt": null,`
            `"p_sid": "r7sLsFetpvUcA0UkfjOr8HcIxVRyBdfVIXCHWvcK",`
            `"ttl": "120"`
        `},`
        `"cache": {`
            `"dat_scope": null`
        `}`
    `},`
    `"data": [`
        `{`
            `"user_id": 1010,`
            `"user_guid": "fe5b1a9d-df45-4fce-a181-65289c48ea00",`
            `"username": "karl",`
            `"email": "karl.lulu@anon.com",`
            `"co_id": 85,`
            `"doc_id": 34,`
            `"mobile": "895909",`
            `"gender": 1,`
            `"dateobirth": "1976-03-10 09:53:37",`
            `"postal_addr": "85849",`
            `"fname": "Karl",`
            `"mname": "D",`
            `"lname": "Lulu",`
            `"national_id": "85909",`
            `"passport_id": "89599",`
            `"Trusted": 1,`
            `"ZipCode": null,`
            `"ActivationKey": "8968959",`
            `"ProfessionID": 4,`
            `"avatar": "cd_guig/widget_closet/themes/inspinia_v23/img/a7.jpg",`
            `"theme_id": null,`
            `"signature_id": null,`
            `"timezone_id": null,`
            `"lang_id": null,`
            `"designation_id": 100015,`
            `"company_id": 85,`
            `"user_type_id": 1`
        `}`
    `]`
`}`




**ToDo:**<br>
* - capture response @ LoginComponent ( we are already receiving response @ server.service )<br>
Error Handling:<br>
fields validation:<br>
* - non existent fields
* - admin setting; username or email for user auth
* - admin setting: either username or email for auth
* - developer setting for allowing/dissallow multiple entry