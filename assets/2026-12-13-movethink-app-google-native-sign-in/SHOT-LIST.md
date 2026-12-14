# Shot list: Google sign-in that says google.com (movethink)

Capture on device once the Supabase setting is in and the new build works.

- Before: the iOS "movethink wants to use … to sign in" alert naming the raw supabase.co address
- After: the same alert naming google.com
- Before: Google's account picker header showing the supabase.co address
- After: the account picker header naming movethink
- Crop the account pickers to the header, or blur the account list. Never show any email address or anyone's account.

Source: movethink-app, branch `google-native-sign-in` (b3cc3b7). The "before" shots need a build from before that commit.
