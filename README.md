# Post Reader – Lab 2: Calling a REST API from Flutter

Smart Mobile App Development with AI · Kinneret Academic College

A Flutter app that fetches posts from the JSONPlaceholder REST API, shows them in a list, and sends a new post back with POST.

## Structure

| File | Purpose |
|------|---------|
| `lib/post.dart` | `Post` model with `fromJson` / `toJson` |
| `lib/api_service.dart` | `fetchPosts()` (GET, status check, 10 s timeout) and `createPost()` (POST, expects 201) |
| `lib/main.dart` | `PostListScreen`: `FutureBuilder` with loading / error (Retry) / data states, pull-to-refresh, send button |
| `test/widget_test.dart` | Unit test for the `Post` JSON round-trip |

## Run

```bash
flutter pub get
flutter run -d chrome
```

## Screenshots

| Loading | Post list | Created post |
|---|---|---|
| ![](screenshots/1_loading_spinner.png) | ![](screenshots/2_post_list.png) | ![](screenshots/3_created_post.png) |

## Checklist

- [x] The http package is added and the app runs
- [x] Post model with fromJson and toJson
- [x] fetchPosts() with a status check and a timeout
- [x] The list screen shows the loading, error and data states
- [x] Pull-to-refresh and Retry both work
- [x] createPost() sends a post and the app shows the new id
