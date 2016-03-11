## Interesting links

* Stripe https://atmospherejs.com/mrgalaxy/stripe
* Email verification
    * http://docs.meteor.com/#/full/accounts_sendverificationemail
    * http://www.mightymeteorites.com/articles/how-do-i-send-a-verification-email-using-meteors-user-accounts-package
* Background video:  http://www.coverr.co/

## Dependencies

* Collections2 https://github.com/aldeed/meteor-collection2
* Autoform https://github.com/aldeed/meteor-autoform
* Roles https://github.com/alanning/meteor-roles

## Creación de usuarios y asignación de roles mientras no esté la funcionalidad:
* Debe estar el autopublish y el insecure activado
* Crear usuario: 
    * Abrir consola en el navegador
    * Accounts.createUser({username: "username", password: "password"});
    * Al ejecutarlo, devuelve undefined
    * Para comprobar que se ha creado, ejecutad: Meteor.users.find().fetch()[0]
* Asignar rol:
    * Abrir consola en el navegador
    * Ejecutad Meteor.user.find().fetch()[0]._id para obtener el id del usuario. Copiadlo
    * Abrir un cmd y ejecutar meteor
    * Abrir otro cmd y ejecutar meteor shell
    * En el shell de meteor ejecutar: Roles.addUsersToRoles("id_usuario", "admin"); //Podeis indicar o admin o brisboxer
    * Para comprobar que se ha asignado el rol, en el shell de meteor: Roles.userIsInRole("id_usuario", 'admin');

