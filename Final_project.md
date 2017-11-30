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
LOGIN FACEBOOK 
```java
        loginButton = (LoginButton) findViewById(R.id.login_button);
        loginButton.setReadPermissions(Collections.singletonList("email"));

        loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                handleFacebookAccessToken(loginResult.getAccessToken());
            }

            @Override
            public void onCancel() {
            }

            @Override
            public void onError(FacebookException e) {
            }
        });
```
GoogleMap
```java
    @Override
    public void onMapReady(GoogleMap googleMap) {
        mGoogleMap = googleMap;
        googleMap.setMapType(GoogleMap.MAP_TYPE_NORMAL);

        if(latitude != null & longitude != null) {
            goToLocation(lat, lng);
        }
    }

    private void goToLocation(double lat, double lng) {
        mGoogleMap.addMarker(new MarkerOptions().position(new LatLng(lat, lng)));
        CameraPosition Liberty = CameraPosition.builder().target(new LatLng(lat, lng)).zoom(16).bearing(0).tilt(45).build();
        mGoogleMap.moveCamera(CameraUpdateFactory.newCameraPosition(Liberty));
    }
```