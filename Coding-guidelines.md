## Project structure
## File naming
* **Class Naming:** Class names are written in ​UpperCamelCase like ​`SignInActivity`,​`SignInFragment`<br/>
* **Class Type:** mention type of class in name like:<br/>
  * **Button-** ​`btn_send_pressed.png`<br/>
  * **Adapters -** ​`LocationSearchAdapter`,`AddDataSetListener`<br/>
  * **Interface/Callbacks -** ​`OnLocationSetListener`<br/>
  * **Utils class -** `ValidationUtils`, `FirebaseUtils`<br/>
* **Resource files** mention type of resource as prefix like:<br/>
  * **Button-** ​`btn_send_pressed.png`<br/>
  * **Icons-** ​`ic_star.png`<br/>
  * **Launcher icons-** ​`ic_launcher_calendar.png`<br/>
  * **Menu-** ​`menu_submenu_bg.png`<br/>
  * **Selector state-** ICONNAME_STATENAME like `btn_order_pressed.png`<br/>
* **Layout files** mention Type of components where they are being used with its usage like:<br/>
  * **Activity-** ​`activity_user_profile.xml`<br/>
  * **Dialog-** ​`dialog_change_password.xml`<br/>
  * **Adapters Item-** ​`item_contacts.xml`<br/>
  * **Toollbar -** ​`toolbar_custom.xml`<br/>

## Java codes
## Variable Declaration
* **Member variables Naming:** variables name start with `m`
  * **String name-** ​`String mStrName;`<br/>
  * **TexView textViewName-** ​`TexView mTvName;`<br/>
* **FINAL variables Naming:** variables name in UPPER_CASE  `public ​​static ​​final​​ int ​​SOME​_CONSTANT​=​​42​;`<br/>
* **Android constants/keys naming with prefix:**<br/> 
  * **SharedPreferences -** `PREF_`
  * **Bundle-** `BUNDLE_`
  * **Intent Extra-** `EXTRA_`

## Logical codes 
* **Don't ignore exceptions**<br/>
  `void​ setServerPort(String value) {`<br/>
  `try​​{`<br/>
  `serverPort =​​Integer.​parseInt(value);​`<br/>
  `} catch​​(NumberFormatException e)`<br/>
  `{ // Appropriate Message to user or error handling` 
  `}`<br/>
  `}`

* **Don't catch generic exception**<br/>
 ` try​{`<br/>
  `someComplicatedIOFunction();   ​    // may throw IOException`<br/>
  `someComplicatedParsingFunction();  ​// may throw ParsingException`<br/>
  `someComplicatedSecurityFunction(); //​ may throw SecurityException` <br/>
  `//​ phew, made it all the way`<br/>
  `} catch​​(Exception e) {	     //​ I'll just catch all exceptions`<br/>
  `handleError();	            //​ with one generic handler!` <br/>
  `}`

* **Braces standard braces alignment**<br/>
`public void method() {`<br/>
    `if (condition()) {`<br/>
      `try {`<br/>
        `something();`<br/>
      `} catch (ProblemException e) {`<br/>
        `recover();`<br/>
      `}`<br/>
    `} else if (otherCondition()) {`<br/>
      `somethingElse();`<br/>
    `} else {`<br/>
      `lastThing();`<br/>
    `}`<br/>
  `}`<br/>
* **Mention access specifier -**  `private​​ int ​​mTotal​=​​0​;`<br/>
* **Activity life-cycle order e.g -**

`public ​class ​​MainActivity ​​extends​​ Activity​​{`<br/>
                 `//Order matches Activity lifecycle`<br/>
`@Override​`<br/>
`public​​void​​onCreate​()​ {}`<br/>

`@Override​`<br/>
`public​​void​​onResume​()​ {}`<br/>

`@Override​`<br/>
`public​​void​​onPause​()​ {}`<br/>

`@Override​`<br/>
`public​​void​​onDestroy​()​ {}`<br/>
`}`<br/>
* **App Global Constants -** 
  * Use `AppConstants.java`  for constant/final values<br/>
    `public class AppConstants {`<br/>
       `/*API SERVER URL*/`<br/>
    `public static String BASE_URL="http://server.com/api/v1/";`<br/>
    `public static String SIGNUP_URL=BASE_URL+"register";`<br/>

    `public static String CONTENT_TYPE="application/json; charset=utf-8";`<br/>
      `/*JSON Parsing keys*/`<br/>
    `public static String KEY_PHONE="phone";`<br/>
    `public static String KEY_NAME="name";`<br/>
`}`
   * Avoid writing each line of code within `onCreate()` or any function divide it in functions<br/>
   `@Override`<br/>
    `protected void onCreate(Bundle savedInstanceState) {`<br/>
        `super.onCreate(savedInstanceState);`<br/>
        `setContentView(R.layout.activity_profile);`<br/>
        `findAllViews();`<br/>
        `initialize();`<br/>
        `getProfileData(userId);`<br/>
    `}`<br/>
  * Make app functionality in modules
  * Create and use `requestCode` and `resultCode` for `onActivityResult()` e.g<br/>
`// requestCode`<br/>
`private int final REQUEST_CAMERA=1;`<br/>
  * Use InBuild resultCode `Activity.RESULT_OK` and `Activity.RESULT_CANCELLED`<br/>
  * And in `onRequestPermissionsResult()`<br/>
   `private int final REQUEST_STORAGE_PERMISSION=1;`<br/>
* Use Java and Android API’s e.g<br/>
 `ArrayList<String> nameList;`<br/>
 `Collections.sort(nameList);`<br/>
 `Collections.binarySearch(nameList,"David");`<br/>
 `Collections.fill(nameList,"N/A");`<br/>

## XML codes
* **Use self closing tags -**<br/>
`<TextView​`<br/>
`android:id="@+id/text​_view_profile"`<br/>
`android:layout_width="wrap​_content"`<br/>
`android:layout_height="wrap​_content"​/>`<br/>
* **ID naming -**<br/>
  * `ImageView imgProfile`, `TextView tvName`
## Espresso tests
* Every Espresso test class usually targets an Activity, therefore the name should match the name of the targeted Activity followed by ​Test,​ e.g. ​`SignInActivityTest`<br/>


