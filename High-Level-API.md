To add the play-recaptcha module to an existing web application, please follow the instructions below.

##Pre-requisites
Before you can use the play-recaptcha module, you need to have registered with 
[Google reCAPTCHA](http://www.google.com/recaptcha) to obtain your **private** and **public** keys, which you will need below.

##Build Dependency
The play-recaptcha module is distributed via Maven Central, so you can add the module as a build dependency in SBT. In your top-level *build.sbt* file, add the following:

    libraryDependencies ++= Seq(
      "com.nappin.play" %% "play-recaptcha" % "TBC" 
    )

The useful `%%` syntax means SBT will select the appropriate binary for your Scala version, and `TBC` is the
play-recaptcha module version number to use - since SBT uses ivy the version number can be alternatively be an 
expression such as `1.+`. 

##Configuration
The following configuration settings must be added to your *application.conf* file:

* `recaptcha.privateKey` - this is your private reCAPTCHA key
* `recaptcha.publicKey` - this is your public reCAPTCHA key

Optionally, you can also have the following extra configuration settings:

* `recpatch.requestTimeout` - the timeout duration to use when contacting Google reCAPTCHA. The default is **10 seconds**
* `recpatch.theme` - the reCAPTCHA widget theme to use (see [Google reCAPTCHA standard theme names](https://developers.google.com/recaptcha/docs/customization) for a list of possible values, and what they look like. The default is **red**


##View Template Code Changes
In your view template, you need to include a `recaptchaField` view helper tag within a `form` tag. Here is a very simple example:

    @(userForm: Form[MyModelObject])
    
    ..html header..
    
    @helper.form(action = routes.ExampleForm.submitForm()) {
        @helper.inputText(userForm("field1"))
        @helper.inputText(userForm("field2"))
        @recaptcha.recaptchaField(form = userForm, fieldName = "captcha")
    }
    
    ..html footer..
    

The complete list of `recaptchaField` parameters is as follows (I recommend referencing these by name):
* ``form: Form[_]`` - the Play Form
* ``fieldName: String`` - the name of the field
* ``tabindex: Option[Int]`` - the HTML tabindex, default is ``None``
* ``isRequired: Boolean`` - whether to show the Play ``constraint.required`` message, default is ``false`` (note that the recaptcha field is always processed as if having a **required** form validation constraint)

##Messages
If defined, the following message keys will be used:
* ``fieldName`` (as defined by the parameter to ``recaptchaField`` tag) - the field label
* ``error.required`` - shown if no text entered into the captcha field
* ``error.captchaIncorrect`` - shown if captcha was incorrect
  * default message is ``Incorrect, please try again``
* ``error.recaptchaNotReachable`` - shown if there is an error contacting the reCAPTCHA API (e.g. Network timeout)
  * default message is ``Unable to contact Recaptcha``
* ``error.apiError`` - shown if reCAPTCHA returns a response that the play-recaptcha module doesn't understand (e.g. Google have changed its functionality)
  * default message is ``Invalid response from Recaptcha``

##Controller Code Changes
Within your controller, you simply instantiate a verifier:

    import com.nappin.play.recaptcha.RecaptchaVerifier
    
    val verifier = new RecaptchaVerifier()

Then in your form action, use the verifier's ``bindFromRequestAndVerify`` method much as you would a form's ``bindFromRequest`` method, except it returns a ``Future`` that will eventually return a ``Form`` instance.  Your form action can use this to return an asynchronous response, allowing the Play Framework to process further requests on the current thread, and reactively process the reCAPTCHA response once it is received. The ``map`` and ``fold`` methods are a great way of structuring this code, here is a simple example:

    def submitForm = Action.async { implicit request =>
        implicit val context = scala.concurrent.ExecutionContext.Implicits.global
    
        verifier.bindFromRequestAndVerify(userForm).map { form =>
            form.fold(
                // validation or captcha test failed    
	            errors => {
	                // re-renders the form, with validation error messages etc
	                logger.info("form validation or captcha test failed")
	            	BadRequest(views.html.form(errors))
	            },
	            
	            success => {
	                logger.info("User is " + success)
	                
	                // only store simple message in flash
	                val saveMessage = "User " + success.username + " has been registered" 
	                
	                // use POST-Redirect-GET to avoid repeated form submissions on browser refresh
	                Redirect(routes.ExampleForm.result).flashing("save.message" -> saveMessage)
	            }
            )
        }    
    }

##Troubleshooting
The play-recaptcha module checks the application configuration upon startup, and if it finds some fatal problems it will refuse to startup. If this happens you should see a message like the following in your application logs:

**put example here**

The play-recaptcha module uses the Play logging mechanism to log any errors it encounters. To see more details, you can explicitly set the log level for the `com.nappin.play.recaptcha` package as follows:
* **info** - Logs details of captcha challenges and responses, as a brief summary for each call
* **debug** - Logs lots of details of what it is doing

An example logback configuration setting to add to your *logger.xml* file would be as follows:

    <logger name="com.nappin.play.recaptcha" level="debug"/>