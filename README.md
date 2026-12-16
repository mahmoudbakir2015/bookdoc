# 🩺 BookDoc

**Onboarding** · **Home screen** · **VCare auth code**

See how a Flutter app for doctor appointments starts to take shape. BookDoc currently has onboarding and home screens, plus networking code for VCare authentication.

## From onboarding to the API

- Onboarding and home screens so far, with app routing and theming in place
- Networking core with Dio + Retrofit: auth endpoints (login/register), typed API errors
- BLoC (flutter_bloc) for state management, get_it for dependency injection
- Models with freezed and json_serializable
- easy_localization, flutter_secure_storage, native splash, flutter_screenutil

## 🛠️ Try it locally

From the project root, try the commands below. Startup has not been tested for this README.

```bash
flutter pub get
flutter run
```
