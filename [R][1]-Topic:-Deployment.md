It's the final week of developing the dating app, and we are almost ready to set the app up for deployment. There's a wide range of hosting platforms out there, ranging from free and open source, to paid/membership services. In this article we'll be looking at some of the most popular platforms of 2020.

## Amazon Web Services
AWS is the market-leading cloud platform, and is considered a safe choice for hosting modern applications. They have thousands of services, so there is a solution for every requirement. It supports many languages, including NodeJS. Their services are paid, but there is a free tier for the first 12 months.

* It is secure and reliable, protected privacy as it is stored in the AWS data centres. Their infrastructure is designed to keep it safe, no matter the size.
* Easy integration with other Amazon Web Services
* Pay as you go, you can compose a hosting package that meets your requirements.
* No capacity limits, you can freely change the capacity later on if your initial estimations were off.

The huge amount of services and options AWS offers can be quite overwhelming for new developers. Documentation is available, but often expects you to have deployment/backend experience to some degree. Their technical support charges money: you need to pay for one of their support packages.

## Google Cloud
Google is becoming more and more popular as a reliable Cloud Storage Proivder. It is growing their number of cloud services, closing the gap with Amazon Web Services. It's standard class is slightly cheaper than Amazon's (0,020 USD/GB/month), while their Coldline class is slightly more expensive (0,007 USD/GB/month).

* Google Cloud has good documentation. Hundreds of pages, including API reference guides.
* Has a documentation category for SDKs (devkits).
* Very good choice if you use other Google Cloud Storage services, as they integrate well.
* You can store your data in many regions (NA, SA, EU, AS, AU).

Like Amazon, the Google Cloud platform might not be the best for beginning developers. The support fee is quite hefty (150 USD/month for the most basic service), as is downloading data from the Google Cloud Storage. Developers have also said to find the GC interface quite confusing, getting lost browsing through the menus.

## Heroku
When it comes to app hosting, developers often have Heroku as one of their personal favourites. It is very developer-friendly and comes with lots of advantages.

* It supports a wide range of environments and languages, including NodeJS.
* Offers seamless third party integration.
* Comes with tons of plugins and services.
* Lets you deploy your app across multiple regions.
* Amazing documentation that's useful for both beginners and experienced devs.

Heroku seems to be a very good choice for our application, as it offers many free services and extended documentation, tutorials and support. We'll explore one more cloud platform before making our decision.

## RedHat OpenShift
OpenShift is an open source cloud platform that offers different plans, including a free starter package. Experienced developers say it is very pleasant in use.

* It supports many languages, including NodeJS.
* Easy to use, gradual learning curve.
* Clear, but minimalistic web interface. Very extended CLI.
* With more experience, you can customize OpenShift however you want. For example, you can create specialized tasks for the application that you're hosting on it. 

However, the free plan seems to be very limited, so as your application grows, you're quickly forced to switch over to a paid package. It is also said that the documentation is poor, and there is little support from the community (official customer support is lacking).

## Our platform of choice
Taking everything into consideration, we'll be using **Heroku** for the deployment of our dating app. As this platform offers the perfect balance between services/options and ease of use, it is by far the best choice for our current project. Both the GUI and Heroku command line interface are very user friendly, and there seems to be more than enough information on how to get started. Even if we happen to run into any problems, we are confident that the extended documentation and involved community will help us troubleshoot and fix this quickly.

By choosing Heroku based on its user friendliness, we reserve more time for ourselves to work on the dating app's features and further research. We've already tested Heroku and deployed an older version of our app (in a different repository), which, after some trial and error, worked out fine. By the end of this week (week 3), we'll be testing and deploying the complete version of our app.

## Sources
Cloud Application Platform | Heroku. (2020, April 7). Retrieved from https://www.heroku.com/

Kubernetes vs Openshift. (n.d.). Retrieved April 7, 2020, from https://www.slant.co/versus/11649/24867/~kubernetes_vs_openshift

Red Hat OpenShift Container Platform, Built on Kubernetes. (n.d.). Retrieved April 7, 2020, from https://www.openshift.com/

Team, D. (2018, September 15). AWS Advantages & Disadvantages | Advantages of Cloud Computing. Retrieved from https://data-flair.training/blogs/aws-advantages/

Vidal, J. (2018, November 19). Google Cloud Storage: Pros/Cons and how to use it with JavaScript. Retrieved from https://medium.com/dailyjs/google-cloud-storage-pros-cons-and-how-to-use-it-with-javascript-ea9ce60a94c0

Vidal, Jose. (2018, February 23). Amazon S3 pros, cons and how to use it with JavaScript. Retrieved from https://codeburst.io/amazon-s3-pros-cons-and-how-to-use-it-with-javascript-701fffc89154