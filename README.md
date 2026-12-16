# My money: set up on Netlify + Supabase

This folder is a complete website. It doesn't need a build step.

| File | What it is |
|---|---|
| `index.html` | The app |
| `config.js` | Your Supabase project URL and key (you edit this) |
| `supabase.sql` | Creates the database table and its security rules |
| `netlify.toml` | Netlify settings (publish folder, security headers) |

## 1. Set up the database (Supabase)

1. Open your Supabase project, go to the **SQL Editor**, paste in all of `supabase.sql` and click **Run**.
2. In the project's **API settings**, copy:
   - the **Project URL** (like `https://abcd1234.supabase.co`)
   - the **anon / publishable** key. Do **not** use the `service_role` / secret key: it skips the security rules.
3. Put both into `config.js`.

## 2. Put it on Netlify

Pick one:

- **Drag and drop:** go to <https://app.netlify.com/drop> and drop the whole `my-money` folder onto it.
- **From Git:** push this folder to a GitHub repo and add it in Netlify as a new site. Leave the build command empty and set the publish directory to `.` (already set in `netlify.toml`).

Note your site address, for example `https://my-money-abc.netlify.app`.

## 3. Point Supabase sign-in at your site

In Supabase → **Authentication → URL Configuration**, set **Site URL** to your Netlify address. This makes the confirmation email link go back to your site.

## 4. Create your login

Open your site and enter your email and a password, then click **Create account**. Confirm the email, then sign in.

**Recommended:** once your account exists, turn off new sign-ups in Supabase's Authentication settings ("Allow new users to sign up"). Then nobody else can create an account on your project. Even if they could, they would only see their own empty data.

## Moving your data from the Claude version

In the Claude version, go to **Rules & data → Download backup**. On your Netlify site, sign in and use **Rules & data → Restore backup** with that file.

## Good to know

- Your key in `config.js` is meant to be public. The database rules in `supabase.sql` are what keep your data private: each signed-in user can only read and change their own rows.
- Data loads when you sign in and refreshes when you come back to the tab. Open the site on another device and you'll see the same data.
- If `config.js` isn't filled in, the app offers to save in that browser only.
