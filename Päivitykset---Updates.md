* anchor_link on päivitys 1.6 versiosta 2.x sarjaan aiheuttaa häiriötä. Tämä voi aiheuttaa olemassaoleville asennuksille päivitysongelmia. Workaround: unistall ja lisää takaisin. Tarkista, että riippuvuudet (fakeobjects ja libraries) ovat mukana. Moduulipäivitystä ei vielä toteutettu jakeluun.


Anchor link module requires the CKEditor Link library. Download it (https://ckeditor.com/addon/link) and place it in the libraries folder (/libraries). Before you can use the FakeObjects module, you need to download the plugin from ckeditor.com and place it in /libraries/fakeobjects. Check the README.txt for more information. Get the plugin here. (Tällä hetkellä käytössä FakeObjects versio Plugin not detected)
