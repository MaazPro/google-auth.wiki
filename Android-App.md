- Paste this command in the terminal to create the android project `npx create-expo-app -t expo-template-blank-typescript`
- Provide a name for the project in this case `google-auth`.
- cd to `google-auth`.
- Install google library by running the following command in the terminal `npx expo install @react-native-google-signin/google-signin`.
- Go to `app.json` file and paste the following codes under `plugins` `["@react-native-google-signin/google-signin"]`.
- Build the project by running the following command in the terminal `npx expo run:android`. This should auto generate the package name in this case it `com.maazkhalique.googleauth`. The `package` name will be added in the same file.
- Go to the `App.tsx` file and make the following changes :- 

