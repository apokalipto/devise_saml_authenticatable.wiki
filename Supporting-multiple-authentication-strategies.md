You can support multiple, optional authentication strategies (including `database_authenticatable`) by namedspacing routes and tracking how each user logged in.

Make sure you're aware of [#22](https://github.com/apokalipto/devise_saml_authenticatable/issues/22) when using database authentication.

## Routes

There might be a better way, but we're currently mapping routes manually when using multiple authentication strategies. We have our own `SamlSessionsController` as you can see below.

```ruby
devise_for :users, skip: :all
# database_authenticatable users
get "login" => "auth#login", as: :new_user_session
post "auth" => "auth#index", as: :user_session
get "auth/logout" => "auth#logout", as: :destroy_user_session

# opt-in saml_authenticatable
devise_scope :user do
  scope "users", controller: 'saml_sessions' do
    get :new, path: "saml/sign_in", as: :new_user_sso_session
    post :create, path: "saml/auth", as: :user_sso_session
    get :destroy, path: "sign_out", as: :destroy_user_sso_session
    get :metadata, path: "saml/metadata", as: :metadata_user_sso_session
    match :idp_sign_out, path: "saml/idp_sign_out", via: [:get, :post]
  end
end
```

## Controller

Our custom `SamlSessionsController` inherits from this gem's `Devise::SamlSessionsController` and adds an `after_filter` to store the warden `winning_strategy` so we know SAML was used to log in for this user.

Our logout button uses `destroy_user_session_path`, which is a custom action that uses the default `sign_out` to sign out regardless of scope; then redirects to `destroy_internal_user_sso_session_path` if the winning strategy was SAML so that the user is signed out of the IdP.

```ruby
class SamlSessionsController < Devise::SamlSessionsController
  after_filter :store_winning_strategy, only: :create

  private

  def store_winning_strategy
    warden.session(:user)[:strategy] = warden.winning_strategies[:user].class.name.demodulize.underscore.to_sym
  end
end
```