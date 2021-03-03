The ticket is https://support.gluu.org/9424

1. The are two servers
   - Gluu CE with Passport
   - Any external OpenID Provider, you can use gluu
1. Create one user at external OpenID Provider with Unicode name like `unicθde tεster`
1. Configure one `passport-openidconnect` provider in `Gluu CE with Passport`.
1. Use any oidc client which request for oidc auth to your `Gluu CE with Passport`.
1. request for login and select `external OpenID Provider` for auth login
1. Now, you are at external provider and enter the user details which has unicode name
1. Auth done
1. Now check, user in your `Gluu CE with Passport` has correct user with correct unicode name  like `unicθde tεster`