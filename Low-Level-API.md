The play-recaptcha Low Level API has the same pre-requisites, requirements and configuration as the High level API, but differs as detailed below. To understand this better I recommend reading the [Google reCAPTCHA developer docs](https://developers.google.com/recaptcha/docs/display).

##View Template
In your view template, you need to include a ``recaptcha.recaptchaWidget`` view helper tag, which has the following parameters (I recommend referencing these by name):

* Explicit parameters:
  * ``error: Option[String]`` - the reCAPTCHA error code, default is ``None``
  * ``tabindex: Option[Int]`` - the HTML tabindex, default is None
* Implicit parameters:
  * ``request: Request[AnyContent]`` - the current web request
  * ``lang: Lang`` - the current language (from the request)

The error code is passed to the reCAPTCHA API to render the widget, although I've never seen this produce anything visual to help the end user. No messages (labels, error messages etc) are used by the ``recaptcha.recaptchaWidget``, you will need to handle this yourself along with the rest of the HTML for your form field. The custom messages defined in the High Level API as shown by reCAPTCHA are passed by the ``recaptcha.recaptchaWidget``, as is the Play i18n/reCAPTCHA language integration.

##Controller
Within your controller, you simply instantiate a verifier:

    import com.nappin.play.recaptcha.RecaptchaVerifier
    
    val verifier = new RecaptchaVerifier()

Since the play-recaptcha module uses futures, we also need to have an execution context in scope, e.g.:

    implicit val context = scala.concurrent.ExecutionContext.Implicits.global

Then to check whether a captcha response is valid, use the verifier's ``verify`` method. This has the following parameters:

* explicit parameters:
  * ``challenge: String`` - The recaptcha challenge
  * ``response: String`` - The recaptcha response, to verify
  * ``remoteIp: String`` - The IP address of the end user
* implicit parameters:
  * ``context: ExecutionContext`` - used for future execution

The ``verify`` method does the following:

1. The reCAPTCHA API is invoked reactively to verify the user's captcha response, and a ``Future`` is returned back to your code
1. When the reCAPTCHA API responds, the result is asynchronously processed
  1. If this fails the ``Future`` is populated with an ``Error`` (e.g. captcha was invalid, timeout, or an API error)
  1. If all is ok the ``Future`` is populated with a ``Success``

Note that it doesn't check whether the ``response`` parameter is empty, it calls reCAPTCHA regardless.

The ``verify`` method returns a ``Future[Either[Error, Success]]``

This method can also throw ``IllegalStateException`` if it encounters odd situations like the play-recaptcha module isn't enabled (e.g. because of missing mandatory configuration). You shouldn't need to explicitly catch this exception, as this is a fatal error you should only get if you've made a development error (you test your application thoroughly, right?).

An ``Error`` result has a ``code`` property you will need to inspect, which can be the result from reCAPTCHA itself (see [Google reCAPTCHA Error Code Reference](https://developers.google.com/recaptcha/docs/verify)) or one of the internal constants defined in ``RecaptchaErrorCode`` (e.g. ``apiError``).

The ``map`` and ``fold`` methods area great way of handling the ``Future`` and ``Either``, so here is a simple example:

    verifier.verify(challenge, response, remoteIp).map { response =>
        response.fold(   
            error => {
                // captcha incorrect or a technical error
            },  
            success => {
                // captcha passed
            }
        )   
    }