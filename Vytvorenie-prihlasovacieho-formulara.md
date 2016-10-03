## Vytvorenie aplikácie formulara
Podľa [návodu na vytvorenie aplikácie v android studiu](https://github.com/lenkojan/gjar_android/wiki/Prvy-projekt) vytvoríme aplikáciu nasledujúcimi parametrami :
* Application name : LoginFormApp
* Company domain : gjar_po.sk
* Minimum SDK : API 15
V okne výberu šablóny vyberieme "Empty activity"."Activity Name" zadáme LoginActivity a "Layout Name" zmeníme na activity_login.

## Pridanie obrázka do aplikácie
Obrázok [gjar.png](https://github.com/lenkojan/gjar_android/blob/master/resources/gjar.png) skopírujeme do zložky [appRootDirectory]\app\src\main\res\drawable kde appRootDirectory je adresár našej aplikácie.

## Editácia activity_login.xml
Pomocou panela Project(Alt+1) vyberieme activity_login.xml. Prepneme sa na "Text" záložku a nahradíme zdrojový kód následným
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
RelativeLayout je obaľujúci element ktorý zapúzdruje(drží pokope) iné elementy v nom obsiahnuté. Zároveň určuje aj ich relatívnu polohu k iným elementom. Blyzšie info k RelativeLayout najdete [tu](https://developer.android.com/guide/topics/ui/layout/relative.html).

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
Pri prepnutí na "Design" záložku by sme mali vidieť podobnú obrazovku ako uvedenú nižšie

![Login activity xml](https://github.com/lenkojan/gjar_android/blob/master/resources/screens/login_project/login_xml.png)

