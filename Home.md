Welcome to the Cartoon wiki!

A demo app to showcase the Hilt and Architecture components 

when developing for multi module project Hilt follow the component dependency approach and all the feature module should follow the Dagger . The hilt only serves in `App` module or any root module and the feature module dependency should be expose with @EntryPoint annotation with installIn as AndroidComponents.

For more info https://developer.android.com/training/dependency-injection/hilt-multi-module