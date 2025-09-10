## Installation

Add to _build.gradle_:

```
implementation 'com.github.mobarokOP:ImageSlider:1.0.0'
```

Add to _settings.gradle_:

``` Under ependencyResolutionManagement >> repositories
			maven { url 'https://jitpack.io' }
```

## Include ImageSlider in your layout

``` xml

    <com.mobarokOP.ImageSlider
        android:id="@+id/imageSlider"
        android:layout_height="300dp"
        android:layout_width="match_parent"
        app:autoSlide="true"
        app:slideDelay="2000"
        app:itemScaleType="FIT_XY"
        app:itemMargin="20dp"
        app:itemPadding="50dp" />
```

## Load Slider's

All available options with default values:
``` java

  ImageSlider imageSlider = findViewById(R.id.imageSlider);
        // Replace with your ImageSlider's ID

        ArrayList<SlideModel> imageList = new ArrayList<>();
        // ↑↑↑ Create a list of SlideModel objects

        imageList.add(new SlideModel(R.drawable.bukhari_head));
        // ↑↑↑ Only Load Image Form Drawable

        imageList.add(new SlideModel("https://cdn.pixabay.com/photo/2024/05/27/07/46/bee-8790316_640.jpg"));
        // ↑↑↑ Only Load Image From URL

        imageList.add(new SlideModel("https://cdn.pixabay.com/photo/2022/01/30/13/33/github-6980894_960_720.png","https://github.com/mobarokOP"));
        // ↑↑↑ Load Image From URL with Open Link

        imageList.add(new SlideModel(R.drawable.arif_bin_banner, "Title 2", "Description 2"));
        // ↑↑↑ Load Image From Drawable with Title and Description

        imageList.add(new SlideModel("https://i.ibb.co.com/qgDTsSk/465781910-518730594331898-9051687400886787353-n.jpg", "Mobarok Hossain", "Click Hare to Visit my Facebook", "https://www.facebook.com/mukutOP"));
        // ↑↑↑ Load Image From URL with Title, Description and Open Link

        imageSlider.setItems(MainActivity.this, imageList);
        // ↑↑↑ Set the list of SlideModel objects to the ImageSlider


        imageSlider.setItemClickListener(new OnItemClickListener() {
            @Override
            public void onItemClick(int position) {
                //Handle item click here via position
                Toast.makeText(MainActivity.this, "Clicked: "+position, Toast.LENGTH_SHORT).show();
            }
        });
        // ↑↑↑ Set an OnItemClickListener to handle item clicks



```

## One more thing
If you have any suggestions on making this lib better, write me, create issue or write some code and send pull request.

## License

Created with ❤️ by [Mobarok Hossain](http://mobarokop.github.io/)
```
Copyright 2025 Mobarok Hossain

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
