

Current Rake Routes
```
                  Prefix Verb   URI Pattern                                     Controller#Action
        new_user_session GET    /login(.:format)                                devise/sessions#new
            user_session POST   /login(.:format)                                devise/sessions#create
    destroy_user_session DELETE /logout(.:format)                               devise/sessions#destroy
           user_password POST   /password(.:format)                             devise/passwords#create
       new_user_password GET    /password/new(.:format)                         devise/passwords#new
      edit_user_password GET    /password/edit(.:format)                        devise/passwords#edit
                         PATCH  /password(.:format)                             devise/passwords#update
                         PUT    /password(.:format)                             devise/passwords#update
cancel_user_registration GET    /cancel(.:format)                               devise/registrations#cancel
       user_registration POST   /                                               devise/registrations#create
   new_user_registration GET    /signup(.:format)                               devise/registrations#new
  edit_user_registration GET    /edit(.:format)                                 devise/registrations#edit
                         PATCH  /                                               devise/registrations#update
                         PUT    /                                               devise/registrations#update
                         DELETE /                                               devise/registrations#destroy
       api_user_projects GET    /api/users/:user_id/projects(.:format)          api/v1/projects#index {:format=>:json}
                         POST   /api/users/:user_id/projects(.:format)          api/v1/projects#create {:format=>:json}
    new_api_user_project GET    /api/users/:user_id/projects/new(.:format)      api/v1/projects#new {:format=>:json}
   edit_api_user_project GET    /api/users/:user_id/projects/:id/edit(.:format) api/v1/projects#edit {:format=>:json}
        api_user_project GET    /api/users/:user_id/projects/:id(.:format)      api/v1/projects#show {:format=>:json}
                         PATCH  /api/users/:user_id/projects/:id(.:format)      api/v1/projects#update {:format=>:json}
                         PUT    /api/users/:user_id/projects/:id(.:format)      api/v1/projects#update {:format=>:json}
                         DELETE /api/users/:user_id/projects/:id(.:format)      api/v1/projects#destroy {:format=>:json}
               api_users GET    /api/users(.:format)                            api/v1/users#index {:format=>:json}
                         POST   /api/users(.:format)                            api/v1/users#create {:format=>:json}
            new_api_user GET    /api/users/new(.:format)                        api/v1/users#new {:format=>:json}
           edit_api_user GET    /api/users/:id/edit(.:format)                   api/v1/users#edit {:format=>:json}
                api_user GET    /api/users/:id(.:format)                        api/v1/users#show {:format=>:json}
                         PATCH  /api/users/:id(.:format)                        api/v1/users#update {:format=>:json}
                         PUT    /api/users/:id(.:format)                        api/v1/users#update {:format=>:json}
                         DELETE /api/users/:id(.:format)                        api/v1/users#destroy {:format=>:json}
            api_projects GET    /api/projects(.:format)                         api/v1/projects#index {:format=>:json}
                         POST   /api/projects(.:format)                         api/v1/projects#create {:format=>:json}
         new_api_project GET    /api/projects/new(.:format)                     api/v1/projects#new {:format=>:json}
        edit_api_project GET    /api/projects/:id/edit(.:format)                api/v1/projects#edit {:format=>:json}
             api_project GET    /api/projects/:id(.:format)                     api/v1/projects#show {:format=>:json}
                         PATCH  /api/projects/:id(.:format)                     api/v1/projects#update {:format=>:json}
                         PUT    /api/projects/:id(.:format)                     api/v1/projects#update {:format=>:json}
                         DELETE /api/projects/:id(.:format)                     api/v1/projects#destroy {:format=>:json}

```