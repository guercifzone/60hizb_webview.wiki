# Welcome to the 60hizb_webview wiki!
تطبيق ستون حزب هو تطبيق بسيط  تم  تطويره لغرض  التعلم  ، بحيث التطبيق مفتوح المصدر والكود 
في ملف الصلاحيات  احتجت الى العديد  من الصلاحيات  كالتالي  لاني  استخدمت خاصية الديالوغ في التحميل 


`    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" tools:ignore="ScopedStorage"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.RECORD_AUDIO"/>
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS"/>
<uses-permission android:name="android.permission.WAKE_LOCK"/>`

كما  انني وضعت صفحة رئيسية  للاكتيفتي وباقي الصفحات  تتشارك في ملف واحد رئيس 
ستجد ذلك واضح في ملف  الصلاحيات

***
في ملفات القراء ستجد اني طلبت صلاحيات  التحميل  من المستخدم عبر  الكود  التالي 

`    private void permission_check() {  if (ActivityCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED) {  if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                requestPermissions(new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE}, 100);
                return;
            }
        }
    }`

` public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == 100 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            permission_check();
        } else {
            //   permission_check();
        }
    }`


هذا  الكود  مرتبط  بصلاحيات الايقاض

`<uses-permission android:name="android.permission.WAKE_LOCK"/>`

يمكنك  تغيير السرفر عبر المتغير  التالي انا اخترت سرفر الفيسبوك  لدعم خاصية المشاهدة لاصحاب التواصل  الاجتماعي

`  String hizb1 = "<iframe src=\"https://www.facebook.com/plugins/video.php?height=314&href=https%3A%2F%2Fweb.facebook.com%2Fministere.habous%2Fvideos%2F150553560171094%2F&show_text=false&width=560&t=0\" width=\"360\" height=\"260\" style=\"border:none;overflow:hidden\" scrolling=\"no\" frameborder=\"0\" allowfullscreen=\"true\" allow=\"autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share\" allowFullScreen=\"true\"></iframe>",`

بالنسبة لسرفر التحميل قمت باختيار لسرفر شخصي على استضافة لاني واجهت مشكلتين في التحميل من الفيسبوك  الاولى  هي انتهاء صلاحية التحميل من الفيسبوك  وانه عليك  انشاء  رابط جديد للتحميل كل 24 ساعة  اما بالنسبة لغوغل فالمشكلة تقتصر على الصلاحية ومحدودية  الاستخدام حوالي 500 تحميل في اليوم لجميع المستخدمين  انشات سرفر ورفعت عليه  الملفات المراد تحميلها 

`switch (position){
    case 0:

        downloadTask.execute( "https://dl.sndup.net/f6vv/hizb01.mp3");


        break;
    case 1:
        downloadTask.execute("https://hizb60.000webhostapp.com/02.mp3");
`
بالنسبة للصلاحيات في غوغل فانها تعمل على https وhttp تحتاج  الى ملف صلاحيات  متقدم

مثال للملف 

`<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">https://docs.google.com/</domain>
    </domain-config>
</network-security-config>`

**network_security_config.xml**

   ![التحميل من خلال الديالوغ](https://github.com/guercifzone/60hizb_webview/blob/master/images_app/WhatsApp%20Image%202023-09-22%20at%2017.26.40%20(1).jpeg)


![تشغيل  الفقراء بالترتيب](https://github.com/guercifzone/60hizb_webview/blob/master/images_app/WhatsApp%20Image%202023-09-22%20at%2017.26.40%20(2).jpeg)


![خواص  التحميل او التشغيل متاحة](https://github.com/guercifzone/60hizb_webview/blob/master/images_app/WhatsApp%20Image%202023-09-22%20at%2017.26.40%20(3).jpeg)

![الواجهة الرئيسية للتطبيق](https://github.com/guercifzone/60hizb_webview/blob/master/images_app/WhatsApp%20Image%202023-09-22%20at%2017.26.40.jpeg)

# التطبيق مجاني المصدر متاح للتعلم والاستعمال او الرفع على متجر غوغل بدون قيود محددة