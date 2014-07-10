The play-recaptcha Low Level API operates the same as the High level API, but differs as detailed below. To understand this better I recommend reading the [Google reCAPTCHA developer docs](https://developers.google.com/recaptcha/docs/display).

##View Template
In your view template, you need to include a ``recaptchaWidget`` view helper tag, which has the following parameters (I recommend referencing these by name):

* ``error: Option[String]`` - the reCAPTCHA error code, default is ``None``
* ``tabindex: Option[Int]`` - the HTML tabindex, default is None

##Controller
Within your controller, you simply instantiate a verifier:

    import com.nappin.play.recaptcha.RecaptchaVerifier
    
    val verifier = new RecaptchaVerifier()

Since the play-recaptcha module uses futures, we also need to have an execution context in scope, e.g.:

    implicit val context = scala.concurrent.ExecutionContext.Implicits.global

Then to check whether a captcha response is valid, use the verifier's ``verify`` method. This has the following parameters:

* ``challenge: String`` - The recaptcha challenge
* ``response: String`` - The recaptcha response, to verify
* ``remoteIp: String`` - The IP address of the end user

(it also has an implicit ``context: ExecutionContext`` parameter as defined above)

This method returns a ``Future[Either[Error, Success]]``, where:

* ``Error`` - signifies a reCAPTCHA error, has a ``code`` property which can be the result from reCAPTCHA itself or one of the internal constants defined in ``RecaptchaErrorCode``
* ``Success`` - signifies the captcha response was correct
