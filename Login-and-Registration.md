# Login and logout:
We are using a login and logout views written by Django, imported from django.contrib.auth.view.Login, this view does basic authentication such as verify username and password when users logging in.
  
To better distinguish the imported views and views written by ourselves, we imported auth.view (views from Django) as “auth_view” and app.view (Our views) as “app_view”.
  
    from . import views as app_views
    from django.contrib.auth import views as auth_views
  
### Routing the URLS:
Since all of the links related to login and register is in app “app”, so we will put our urls in app.urls and include them in our project urls (inside the folder that has settings.py).
  
>cam2webui/urls.py
  
    from django.conf.urls import url,include
    urlpatterns = [ 
    url(r'^', include('app.urls')),
    ]
>app/urls.py:
  
    from . import views as app_views
    from django.contrib.auth import views as auth_views
    urlpatterns = [
    url(r'^login/$', auth_views.login, name='login'),
    url(r'^logout/$', auth_views.logout),
    ]
  
If we don’t specify the template for this login view, Django will look for template from `registration/login.html`. But we want to keep our template together inside `app` folder, so we specify the template in the url:
  
    url(r'^login/$', auth_views.login, {'template_name': 'app/login.html'}, name='login'),
  
Besides, after users logged out, we want them to go back to home page, so we use `next_page` parameter to redirect:
  
    url(r'^logout/$', auth_views.logout, {'next_page': '/'}),
  
The Django login view implements a redirect function, all we need to do is to go to `settings.py` and add:
  
    LOGIN_REDIRECT_URL = 'index'
  
(We use the names we defined for our urls here. `index` is the home page.)
  
### Login template:
The website design will not be covered in this documentation. Apart from that, we simply use for loops to display all the field necessary for login and any error corresponding to each field:
  
    {% block content %}
        <form role="form" action="" method="post" class="login-form">
            {% csrf_token %}
            {% for field in form %}
              <p>
              {{ field.label_tag }}<br>
              {{ field }}
              </p>
            {% endfor %}
            <button type="submit" class="btn">Sign in</button>
            {% if form.non_field_errors %}
              <ul class='form-errors'>
                {% for error in form.non_field_errors %}
                    <li>{{ error }}</li>
                {% endfor %}
              </ul>
            {% endif %}
        </form>
    {% endblock %}

Instead of creating a successfully login page after user logged in, it is easier for users to know whether they have logged in by showing the status on the top right corner of the website. Therefore, we will use an if statement in our `base.html`, which all other template extends, so user can see the status in all pages of our website.
  
    {% if user.is_authenticated %}
      <li><a href="/profile/">{{request.user.username}}'s Profile </a></li>
      <li><a href="/logout/">Logout</a></li>
    {% else %}
      <li><a href="/login/">Login</a></li>
      <li><a href="/register/">Register</a></li>
    {% endif %}
`User.is.authenticated` returns `True` if a user has logged in, then the website will display the name of the user with the links to their profile and logout. If it returns `False`, then the website will show the links to login and register.
  
[Useful tutorial](https://simpleisbetterthancomplex.com/tutorial/2016/06/27/how-to-use-djangos-built-in-login-system.html)
  
  
# Register:
  
The first few steps for setting up user registration is like user login:
### Routing the URLS:
Add the url in urlpatterns in `app/urls.py`
  
    url(r'^register/$', app_views.register, name='register'),
### Writing a register view
This time, we are going to create a view for or user registration. Go to `app/views.py`:
  
    def register(request):
        if request.method == 'POST':
            form1 = RegistrationForm(request.POST)
            form2 = AdditionalForm(request.POST)
            if form1.is_valid() and form2.is_valid():
                model1 = form1.save()
                model2 = form2.save(commit=False)
                model2.user = model1
                model2.save()
                return redirect('index')
        else:
            form1 = RegistrationForm()
            form2 = AdditionalForm()
        return render(request, 'app/register.html', {'form1': form1, 'form2': form2})
  
We use two forms to manage user information. `form1` will store required information such as username and password, and `form2` the optional information. The reason we have `commit=False` in `model2 = form2.save(commit=False)` is that we do not want form2 to create a new user, so when we create form2, it does not sync to the database, it allows us to make changes before we sync them. After we assign the form1.user to form2.user, we call `model2.save()` and the data goes to the database. After registration, we will redirect the user to our home page.
### Creating forms
Now it's time to set up our forms. create a file `forms.py' in `app` and import `froms` from Django.
  
    from django import forms
  
We are going to use the form `UserCreationForm` provided by Django as our `form1`, the form contains basic information we must know about our users. The form also needs a model called `User`.
  
    from django.contrib.auth.forms import UserCreationForm
    from django.contrib.auth.models import User
  
From the function above, we assigned `form1` as `RegistrationForm`. We could simply use `UserCreationForm`, but it only comes with username and password and we do want to know more about our user. Therefore, we are going to extend the `UserCreationForm` by creating a form of our own:
  
    class RegistrationForm(UserCreationForm):
        first_name = forms.CharField(max_length=30)
        last_name = forms.CharField(max_length=30)
        email = forms.EmailField(max_length=254)

        class Meta:
            model = User
            fields = ('username', 'first_name', 'last_name', 'email', 'password1', 'password2')
In our `RegistrationForm`, we defined 2 [CharField](https://docs.djangoproject.com/en/1.11/ref/forms/fields/#charfield) and a [EmailField](https://docs.djangoproject.com/en/1.11/ref/forms/fields/#emailfield). If we do not specify `required=False` such as
  
    email = forms.EmailField(max_length=254, required=False)
then it will be a required information, and it will produce an error if users do not fill in in an acceptable format(such as "12345" in `EmailField`).
  
If we want to put some help text next to it, we can do
  
    email = forms.EmailField(max_length=254, help_text='Required.')
and then add the following in the template:
  
    {% if field.help_text %}
      {{ field.help_text }}
    {% endif %}





    from .models import RegisterUser

