## About this project

#### What does this do?
This is a PHP service half of the project that tracks IEPs for students and the data associated with that IEP. Forms are filled out in PowerSchool through a plugin called FormBuilder by AcellaSchool. This application allows printing of the filled out forms to PDFs.

#### Why is this here?
There are many solutions to managing IEPs provided to school districts. However, they come with at a steep price point costing school districts valuable resources that could otherwise be used elsewhere. Therefore, Iron County School District decided to build their own IEP system to manage their IEPs.

##### Evolution of the project.
This project began as just printing portion of the IEP project and the only functionality it could do was fill PDFs with data and give it back for SpEd teachers to download and print. A few problems that this caused is that PDFs are not flexible. PDF form fields are only a certain size and predicting the amount of data to fill a textarea for example was not feasible. Some text would wind up too large or too small and some text would get cut off. The PDF would be created in one font and the data could only be filled in another font. Overall the look of the resulting PDFs was not professional however compliant to the state standards.

Another looming problem is that FormBuilder alone did not have the functionality to rollover all IEP forms so you could start a new IEP. It became expedient that we create a way to be able to start and stop IEPs based on circumstances and print forms for both passed and present IEPs.

To overcome the printing woes, instead of using the fillable PDF files to fill in data we now are switching over to building HTML documents that mimic the forms' layouts. This method is much more flexible. Large bodies of text can be filled in dynamically and force new pages if they are needed. The HTML is converted to an PDF file and the result is given back to the SpEd teacher to print. This resulted in consistent fonts and font size between forms and an easier to follow flow -- overall professional.

Instead of using FormBuilder's workflow of filling out forms we created a new custom page within PowerSchool that acts as the gateway to doing all things IEP called the "IEP Management" page. You can select passed, present, and future IEPs. Mark one as active and fill out forms for anticipated future IEPs.
