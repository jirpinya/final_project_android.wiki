# UNIFY
### Function

- Login เข้าสู่ระบบผ่าน Facebook
- สร้าง New Trip เพื่อทำการนัดเพื่อนหรือบันทึกความจำ
- ดูรายละเอียดข้อมูลและเพื่อนที่เข้าร่วม Trip
- ทำการแก้ไขข้อมูล Trip ได้
- ทำการลบข้อมูล Trip ได้
- Invite a friend to join trip.
- Find a trip to join trip.

## User Interface

![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/screenshot.png)

***

**1. Login :** เป็นหน้าแรกของแอพพลิเคชั่น จะต้องใช้ Facebook Account ในการเข้าสู่ระบบ<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Login.png)

**2. Navigation Drawer Menu :** เป็นส่วนที่แสดงข้อมูล User และ Menu ที่สำคัญได้แก่ My Trips, Find Trip, Add New Trip และ Logout<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Navigation%20Drawer%20Menu.png)

**3. My Trips :** เป็นหน้าที่รวบรวม Trip ทั้งหมดที่เราเข้าร่วม ทั้งที่เป็นคนสร้างเอง และผู้เข้าร่วม<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/My%20Trips.png)

**4. Find Trip :** เป็นหน้าที่ผู้ใช้สามารถค้นหา Trip ต่างๆได้ โดยใช้ชื่อ Trip ในการค้นหา<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Find%20Trip.png)

**5. TripInformation :** เป็นหน้าที่แสดงข้อมูลรายละเอียดต่างๆของ Trip สามารถกด View More เพื่อดูเพื่อนที่เข้าร่วมทั้งหมดได้
- ถ้ายังไม่ join Trip สามารถ 'JOIN' เพื่อเข้าร่วมได้<br>
- ถ้า join Trip แล้วสามารถดูรายละเอียดได้อย่างเดียว<br>
- ถ้าเป็น owner ที่เป็นคนสร้าง Trip นั้นจะสามารถกด 'Edit' เพื่อทำการแก้ไข และลบ Trip ได้<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/TripInformation.png)

**6. Edit Trip :** เป็นหน้าที่ owner สามารถแก้ไข และลบ Trip ได้ <br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Edit%20Trip.png)

**8. New Trip :** เป็นหน้าที่สร้าง Trip เพื่อทำการนัดเพื่อนหรือบันทึกความจำ สามารถเปลี่ยนรูปได้ เลือก location โดย Google Map ได้<br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/New%20Trip.png)

**9. CompanionsTrip :** เป็นหน้าที่แสดง list เพื่อนที่ Join Trip นั้นๆทั้งหมด สามารถกดปุ่ม invite friends เพื่อเพิ่มเพื่อนได้ <br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/CompanionsTrip.png)

**10. Invite Friend :** เป็นหน้าที่ invite friends เข้าสู่ Trip โดยจะแสดง list เพื่อนทั้งหมดที่ยังไม่ Join Trip <br>
## ![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Invite%20Friend.png)

## API
### # FACEBOOK 
ใช้ในการ Login เข้าสู่ระบบ
- URL: https://developers.facebook.com/docs/facebook-login/android
```java
    loginButton = (LoginButton) findViewById(R.id.login_button);
    loginButton.setReadPermissions(Collections.singletonList("email"));

    loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
        @Override
        public void onSuccess(LoginResult loginResult) {
            handleFacebookAccessToken(loginResult.getAccessToken());
        }

        @Override
        public void onCancel() {}

        @Override
        public void onError(FacebookException e) {}
    });
```
### # FIREBASE
**1. ใช้ในการ Authentication**
- URL: https://firebase.google.com/docs/auth/android/facebook-login
```java
    firebaseAuth = FirebaseAuth.getInstance();
    firebaseAuthListener = new FirebaseAuth.AuthStateListener() {
        @Override
        public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
            FirebaseUser user = firebaseAuth.getCurrentUser();
            if (user != null) {
                addUser(user);
                goAllTripActivity();
            }
        }
    };
```

**2. ใช้ในจัดการกับ Realtime Database**<br><br>
2.1 ข้อมูล Trip ทั้งหมด
- URL: https://unify-938ee.firebaseio.com/trips.json<br>
- Response example :
```json
{
 "trips" : {
    "-L-B5ElLdHTGo0dJtFyq" : {
      "beginDate" : "28/11/2017",
      "description" : "ไปเที่ยวกันนะๆ",
      "endDate" : "1/0/2018",
      "id_Trip" : "-L-B5ElLdHTGo0dJtFyq",
      "id_User" : "CzRsjOTmf9Qumqs9ErhkESZmkke2",
      "imagePath" : "https://firebasestorage.googleapis.com/v0/b/unify-938ee.appspot.com/o/images%2F-L-B5ElLdHTGo0dJtFyq.png?alt=media&token=35eeb559-073b-4d65-a201-eba28c7b07cc",
      "latitude" : "33.5903547",
      "location" : "ฟุกุโอะกะ",
      "longitude" : "130.4017155",
      "name" : "Fukuoka Trip",
      "time" : "17:45",
      "userID: 1e2gYfF2beZTdoKaROY8PuS5uE23" : "join",
      "userID: CzRsjOTmf9Qumqs9ErhkESZmkke2" : "join",
      "userID: agishdnwogwGyownGOF" : "join",
      "userID: guiflddysgupyhigFFEJur" : "join"
    },
    "-L-BBtm6MdlZx4z-CiPu" : {
      "beginDate" : "14/11/2017",
      "description" : "ไปเที่ยวๆๆ",
      "endDate" : "15/11/2017",
      "id_Trip" : "-L-BBtm6MdlZx4z-CiPu",
      "id_User" : "1e2gYfF2beZTdoKaROY8PuS5uE23",
      "imagePath" : "https://firebasestorage.googleapis.com/v0/b/unify-938ee.appspot.com/o/images%2F-L-BBtm6MdlZx4z-CiPu.png?alt=media&token=03db290c-8b2d-4e54-9594-32b5515dffae",
      "latitude" : "12.9274258",
      "location" : "Pattaya Walking Street",
      "longitude" : "100.8746721",
      "name" : "Pattaya Trip",
      "time" : "16:10",
      "userID: 1e2gYfF2beZTdoKaROY8PuS5uE23" : "join",
      "userID: guiflddysgupyhigFFEJur" : "join"
    }
  }
}
```
2.2. ข้อมูล Companions ทั้งหมด
- URL: https://unify-938ee.firebaseio.com/companions.json<br>
- Response example :
```json
{
  "companions" : {
    "-L-B5ElMmqwVXECAX9Oc" : {
      "id_Companions" : "-L-B5ElMmqwVXECAX9Oc",
      "id_Trip" : "-L-B5ElLdHTGo0dJtFyq",
      "id_User" : "CzRsjOTmf9Qumqs9ErhkESZmkke2",
      "imagePath" : "https://scontent.xx.fbcdn.net/v/t1.0-1/p100x100/21430348_1636024076431946_7265396762728228322_n.jpg?oh=fb1a9e5f6303e613f9cdc69ca25c3c8a&oe=5A6B32E9",
      "name" : "Jirapinya Eamsangchanchai",
      "status" : "owner"
    },
    "-L-BAkPTiZW_6th58XSk" : {
      "id_Companions" : "-L-BAkPTiZW_6th58XSk",
      "id_Trip" : "-L-B5ElLdHTGo0dJtFyq",
      "id_User" : "1e2gYfF2beZTdoKaROY8PuS5uE23",
      "imagePath" : "https://scontent.xx.fbcdn.net/v/t1.0-1/c0.0.100.100/p100x100/20770409_1483286675091340_7981822781511367750_n.jpg?oh=e18a2c479cf40e1309df8b9219c3322b&oe=5AABD686",
      "name" : "Fiat Thunya",
      "status" : "join"
    }
  }
}
```
2.3. ข้อมูล Users ทั้งหมด
- URL: https://unify-938ee.firebaseio.com/users.json<br>
- Response example :
```json
{
  "users" : {
    "1e2gYfF2beZTdoKaROY8PuS5uE23" : {
      "id_User" : "1e2gYfF2beZTdoKaROY8PuS5uE23",
      "imageUrl" : "https://scontent.xx.fbcdn.net/v/t1.0-1/c0.0.100.100/p100x100/20770409_1483286675091340_7981822781511367750_n.jpg?oh=e18a2c479cf40e1309df8b9219c3322b&oe=5AABD686",
      "name" : "Fiat Thunya"
    },
    "AwmSnGDtyna3DfkzTtirScwp1sP2" : {
      "id_User" : "AwmSnGDtyna3DfkzTtirScwp1sP2",
      "imageUrl" : "https://scontent.xx.fbcdn.net/v/t1.0-1/p100x100/23130785_1984459331836609_9173247540408585665_n.jpg?oh=1a1c484cda348552ecfc01fa36d0bf9f&oe=5AD0724D",
      "name" : "Nathapath Mangkorn"
    },
    "CzRsjOTmf9Qumqs9ErhkESZmkke2" : {
      "id_User" : "CzRsjOTmf9Qumqs9ErhkESZmkke2",
      "imageUrl" : "https://scontent.xx.fbcdn.net/v/t1.0-1/p100x100/21430348_1636024076431946_7265396762728228322_n.jpg?oh=fb1a9e5f6303e613f9cdc69ca25c3c8a&oe=5A6B32E9",
      "name" : "Jirapinya Eamsangchanchai"
    }
}
```

### # Google Map
**1. URL Google Map APIs**: https://developers.google.com/maps/<br>
**2. URL Google Places API**: https://developers.google.com/places/android-api/placepicker

ใช้ในการ Pick Location
```java

    //Request ไปยัง Google Places API
    private void PlacePicker(){
            PlacePicker.IntentBuilder builder = new PlacePicker.IntentBuilder();
            Intent intent;
            try {
                intent = builder.build((Activity) getContext());
                startActivityForResult(intent,PLACE_PICKER_REQUEST);
            } catch (GooglePlayServicesRepairableException e) {
                e.printStackTrace();
            } catch (GooglePlayServicesNotAvailableException e) {
                e.printStackTrace();
            }
    }

    //รับค่าจาก Google Places API 
    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        //pickMap
        if(requestCode == PLACE_PICKER_REQUEST)
        {
            if(resultCode == RESULT_OK){
                Place place = PlacePicker.getPlace(data,getContext());
                //nameLocation
                String nameLocation = String.valueOf(place.getName());
                pickLocation.setText(nameLocation);

                //address
                lat = place.getLatLng().latitude;
                lng = place.getLatLng().longitude;
                goToLocation(lat, lng);

                latitude = Double.toString(lat);
                longitude = Double.toString(lng);
            }
        }
    }

    //การรับค่าจาก Google Map APIs 
    @Override
    public void onMapReady(GoogleMap googleMap) {
        mGoogleMap = googleMap;
        googleMap.setMapType(GoogleMap.MAP_TYPE_NORMAL);

        if(latitude != null & longitude != null) {
            goToLocation(lat, lng);
        }
    }

    //Mark location
    private void goToLocation(double lat, double lng) {
        mGoogleMap.addMarker(new MarkerOptions().position(new LatLng(lat, lng)));
        CameraPosition Liberty = CameraPosition.builder().target(newLatLng(lat,lng)).zoom(16).bearing(0).tilt(45).build();
        mGoogleMap.moveCamera(CameraUpdateFactory.newCameraPosition(Liberty));
    }
```
## TESTING
**- Unit Testing**<br>
ทำการตรวจสอบ Input ในหน้า Add New Trip หรือ Edit Trip ว่ามีคุณสมบัติที่ไม่ถูกต้องหรือไม้ ได้แก่ NameTrip, Description, Time, Date และ Location<br><br>
![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/Unit%20Testing.png)

**- UI testing**<br>
ทำการทดสอบการ Login เข้าสู่ระบบ → สร้าง Trip → ดูข้อมูล Trip → แก้ไข Trip → ลบ Trip → Logout ออกจากระบบ<br>
Video: https://www.youtube.com/watch?v=W508n68r8tc
![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/espresso.jpg)

## VIDEO

**LINK:** [UNIFY [Final_project] Video](https://youtu.be/Z4lNhqRPAeE?list=PLSVEMlz7Tustn0GuuWxpyEr8Zql2lGJ5u)<br>
Video ประกอบด้วย Functions + User Reviews + Monkey<br><br>
![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/video%20screenshot.png)
## PLAYSTORE
https://play.google.com/store/apps/details?id=jirapinya58070014.kmitl.unify<br><br>
![](https://github.com/jirpinya/final_project_android/blob/master/screenshot/playstore.png)

## Link APK
https://drive.google.com/file/d/1OfxOtBfMJUU1q1dmjgKB4_moqYTIWUcG/view?usp=sharing