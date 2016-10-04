## Vytvorenie aplikácie formulára
Podľa [návodu na vytvorenie aplikácie v android studiu](https://github.com/lenkojan/gjar_android/wiki/Prvy-projekt) vytvoríme aplikáciu s nasledujúcimi parametrami :
* Application name : LoginFormApp
* Company domain : gjar_po.sk
* Minimum SDK : API 15
V okne výberu šablóny vyberieme "Empty activity"."Activity Name" zadáme LoginActivity a "Layout Name" zmeníme na activity_login.

## Pridanie obrázka do aplikácie
Obrázok [gjar.png](https://github.com/lenkojan/gjar_android/blob/master/resources/gjar.png) skopírujeme do zložky [appRootDirectory]\app\src\main\res\drawable kde appRootDirectory je adresár našej aplikácie.

## Editácia activity_login.xml
Pomocou panela Project(Alt+1) vyberieme activity_login.xml. Prepneme sa na "Text" záložku a nahradíme zdrojový kód nasledujúcim:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="sk.gjar_po.loginformapp.LoginActivity">
    
</RelativeLayout>
```
RelativeLayout je obaľujúci element ktorý zapuzdrí (drží pokope) iné elementy v ňom obsiahnuté. Zároveň určuje aj ich relatívnu polohu k iným elementom. Blizšie info k RelativeLayout nájdete [tu](https://developer.android.com/guide/topics/ui/layout/relative.html).

V rámci nášho RelativeLayout elementu zadefinujeme najprv obrázok
```xml
<ImageView
        android:id="@+id/image"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:layout_marginBottom="10dp"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:adjustViewBounds="true"
        android:src="@drawable/gjar" />
```
a následne 2 editačné textové polia
```xml
<EditText
        android:id="@+id/login"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/image"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:hint="@string/activity_success_login"
        android:maxLines="1" />

    <EditText
        android:id="@+id/password"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/login"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:hint="@string/activity_success_password"
        android:inputType="textPassword"
        android:maxLines="1" />
```
a tlačidlo
```xml
 <Button
        android:id="@+id/button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/password"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:text="@string/login" />
```
Výsledný zdrojový kód je uvedený nižšie
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="sk.gjar_po.loginformapp.LoginActivity">

    <ImageView
        android:id="@+id/image"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:layout_marginBottom="10dp"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:adjustViewBounds="true"
        android:src="@drawable/gjar" />

    <EditText
        android:id="@+id/login"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/image"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:hint="@string/activity_success_login"
        android:maxLines="1" />

    <EditText
        android:id="@+id/password"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/login"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:hint="@string/activity_success_password"
        android:inputType="textPassword"
        android:maxLines="1" />

    <Button
        android:id="@+id/button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/password"
        android:layout_marginLeft="@dimen/side_margin"
        android:layout_marginRight="@dimen/side_margin"
        android:text="@string/login" />
</RelativeLayout>
```
Pri prepnutí na "Design" záložku by sme mali vidieť podobnú obrazovku ako je uvedená nižšie

![Login activity xml](https://github.com/lenkojan/gjar_android/blob/master/resources/screens/login_project/login_xml.png)

## Editácia LoginActivity
Pomocou panela Project(Alt+1) vyberieme LoginActivity a nahradíme zdrojový kód nasledujúcim:
```java
package sk.gjar_po.loginformapp;

import android.content.Intent;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

// definicia triedy pre LoginActivity
public class LoginActivity extends AppCompatActivity {

    // odkaz na editacne pole na zadanie prihlasovacieho mena
    EditText mLoginEditText;
    // odkaz na editacne pole na zadanie hesla
    EditText mPasswordEditText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // nastavenie uzivatelskeho rozhrania definovaneho v activity_login.xml
        setContentView(R.layout.activity_login);
        // nastavenia odkazov na editacne polia pre login a password
        mLoginEditText = (EditText) findViewById(R.id.login);
        mPasswordEditText = (EditText) findViewById(R.id.password);
        // definicia akcie volanej pri stlaceni tlacidla s priradenym Id button
        findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                // ziskanie textu z editacneho pola pre login
                String login = mLoginEditText.getText().toString();
                // ziskanie textu z editacneho pola pre password
                String password = mPasswordEditText.getText().toString();
                // overenie ci login a password boli vyplnene
                if ("".equals(login) && "".equals(password)) {
                    // ak ano tak zavolaj metodu dispatchSuccessIntent s vyplnenym login a password
                    dispatchSuccessIntent(login, password);
                } else {
                    // ak nie tak zobraz hlasku
                    Toast.makeText(LoginActivity.this, "Please provide a login and password", Toast.LENGTH_LONG).show();
                }
            }
        });

    }

    // metoda na odoslanie dat obrazovke SuccessActivity
    private void dispatchSuccessIntent(String login, String password) {
        // vytvorenie systemoveho volania
        Intent intent = new Intent(this, SuccessActivity.class);
        // vytvorenie a naplnenie objektu na prenos dat
        Bundle b = new Bundle();
        b.putString(SuccessActivity.ARG_LOGIN, login);
        b.putString(SuccessActivity.ARG_PASSWORD, password);
        // priradenie dat systemovemu volaniu
        intent.putExtras(b);
        // odoslanie systemoveho volania
        startActivity(intent);
    }
}
```

## Vytvorenie novej aktivity (obrazovky)
Podľa nižšie uvedeného obrázka vytvoríme novú aktivitu pomocou šablóny "Empty activity".

![Success activity](https://github.com/lenkojan/gjar_android/blob/master/resources/screens/login_project/new_activity.png)

Následne nastavíme "Activity name" na SuccessActivity. Automaticky by "Layout Name" malo byť nastavené na activity_success.xml. Ak nie, vyplníme podľa nižšie uvedeného screenshotu.

![Success activity 2](https://github.com/lenkojan/gjar_android/blob/master/resources/screens/login_project/new_activity_2.png)

## Editácia activity_success.xml
Pomocou panela Project(Alt+1) vyberieme activity_success.xml. Prepneme sa na "Text" záložku a nahradíme zdrojový kód naseledujúcim:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="sk.gjar_po.loginformapp.LoginActivity">

    <TextView
        android:id="@+id/title_text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="20dp"
        android:text="@string/activity_success_text" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignBaseline="@+id/login"
        android:layout_marginRight="10dp"
        android:layout_toLeftOf="@+id/login"
        android:text="@string/activity_success_login" />

    <EditText
        android:id="@+id/login"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_alignParentRight="true"
        android:layout_below="@+id/title_text"
        android:layout_marginRight="10dp" />

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignBaseline="@+id/password"
        android:layout_marginRight="10dp"
        android:layout_toLeftOf="@+id/password"
        android:text="@string/activity_success_password" />

    <EditText
        android:id="@+id/password"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_alignParentRight="true"
        android:layout_below="@+id/login"
        android:layout_marginRight="10dp"
        />
</RelativeLayout>
```
Pri prepnutí na "Design" záložku by sme mali vidieť podobnú obrazovku ako je uvedená nižšie

![Success activity xml](https://github.com/lenkojan/gjar_android/blob/master/resources/screens/login_project/success_xml.png)

## Editácia SuccessActivity
Pomocou panela Project(Alt+1) vyberieme SuccessActivity a nahradíme zdrojový kód nasledujúcim:
```java
package sk.gjar_po.loginformapp;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.widget.EditText;

// definicia triedy pre SuccessActivity
public class SuccessActivity extends AppCompatActivity {

    public static final String ARG_LOGIN = "login";
    public static final String ARG_PASSWORD = "password";

    // odkaz na zobrazovacie pole na zobrazenie prihlasovacieho mena
    EditText mLoginTextView;
    // odkaz na zobrazovacie pole na zobrazenie prihlasovacieho hesla
    EditText mPasswordTextView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // nastavenie uzivatelskeho rozhrania definovaneho v activity_success.xml
        setContentView(R.layout.activity_success);
        // nastavenia odkazu na zobrazenie pola pre login
        mLoginTextView = (EditText) findViewById(R.id.login);
        // znefunkcnenie editacnej funkcionality
        mLoginTextView.setKeyListener(null);
        // nastavenia odkazu na zobrazenie pola pre login
        mPasswordTextView = (EditText) findViewById(R.id.password);
        // znefunkcnenie editacnej funkcionality
        mPasswordTextView.setKeyListener(null);
        // zistenie ci boli poslane data cez systemove volanie
        if (getIntent().getExtras() != null) {
            // zistenie ci bol poslany login a nastavenie poslanej hodnoty do widgetu mLoginTextView
            if (getIntent().getExtras().containsKey(ARG_LOGIN)) {
                mLoginTextView.setText(getIntent().getExtras().getString(ARG_LOGIN));
            }
            // zistenie ci bolp poslane heslo a nastavenie poslanej hodnoty do widgetu mPasswordTextView
            if (getIntent().getExtras().containsKey(ARG_PASSWORD)) {
                mPasswordTextView.setText(getIntent().getExtras().getString(ARG_PASSWORD));
            }
        }
    }

}
```
