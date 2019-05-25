Documentation for FindSim

FindSim: A Framework for Integrating Neuronal Data and Signaling Models

[<span class="underline">http://findsim.ncbs.res.in/</span>](http://findsim.ncbs.res.in/)

**Welcome to FindSim**

FindSim project involves following broad sections:

**A: SANKET**

**FindSimWeb**, Open Neuronal Signaling Consortium seeks to develop
data-driven, rigorously parameterized models of neuronal signaling
across scales, in health and disease, and in a range of systems.

## **SANKET** 

The Signaling And Neurophysiology Knowledge-resource for Experiments and
Theory (SANKET) seeks to develop data-driven, rigorously parameterized
models of neuronal signaling across scales, in health and disease, and
in a range of systems. The data, models, and tools are open so as to
serve as a community resource for research, teaching, and translation.

The Open Neuronal Signaling Consortium data, models, and tools are open
so as to serve as a community resource for research, teaching, and
translation.

![](media/image1.png)

**B:**
**[FindSimInterface](http://findsim.ncbs.res.in/findsiminterface/)**
**Link:
[<span class="underline">http://findsim.ncbs.res.in/findsiminterface/</span>](http://findsim.ncbs.res.in/findsiminterface/)
FindSimInterface**, provides maps models of neural and cellular
signaling to experimental protocols and readouts. It runs the experiment
on the model, and provides a score that reports how closely the two
match.

After entering into the website of FindSim Interface following window
appears

**Landing Page:**

Login with your username and password;

For example:

**User name**: abc

**Password**: your webmail password

![](media/image2.png)

**C: FindSimDB,** a collection of structured specification of experiment
and its mapping to the simulation, implemented as a findsim files.

**What else should be done on FindSim Interface**

**FindSim:** A Framework for Integrating Neuronal Data and Signaling
Models

Top menus consists of

**Content**

**Structure**

*Blocks*: Configure what block content appears in your site's sidebars
and other regions.

*Content types*: Manage content types, including default status, front
page promotion, comment settings, etc.

*Display Suite*: Manage layouts for entities and configure fields, view
modes etc.

*Field collections*: Manage fields on field collections.

*Menus*: Add new menus to your site, edit existing menus, and rename and
reorganize menu links.

*Pages*: Add, edit and remove overridden system pages and user defined
pages from the system.

*Panels*: Get a bird's eye view of items related to Panels.

*Quicktabs*: Create blocks of tabbed content.

*Views*: Manage customized lists of content.

**Appearance**

Set and configure the default theme for your website. Alternative
**themes** are available.

**Install new theme**

***Enabled themes***

***Bartik 7.61 (default theme)*:** A flexible, recolorable theme with
many regions.

***Garland 7.61*:** A multi-column theme which can be configured to
modify colors and switch between fixed and fluid width layouts.

**NCBS:** *Basic NCBS Theme*

***Seven 7.61*:** A simple one-column, tableless, fluid width
administration theme.

***Stark 7.61*:** This theme demonstrates Drupal's default HTML markup
and CSS styles. To learn how to build your own theme and override
Drupal's default code, see the [<span class="underline">Theming
Guide</span>](http://drupal.org/theme-guide).

***WeebPal Backend 7.61*:** Backend theme from WeebPal

***Disabled theme*: Profiler 7.x-2.0**

Library library that allows an install profile to be defined as a
Drupal.info file.

**Administration theme:** Use the administration theme when editing and
creating content

Update option shows Last checked: 0 sec ago
([<span class="underline">Check
manually</span>](http://findsim.ncbs.res.in/findsiminterface/?q=admin/reports/updates/check&destination=admin/appearance/update));
All of your projects are up to date.

**Setting**

These options control the default display settings for your entire site,
across all themes. Unless they have been overridden by a specific theme,
these settings will be used.

**People**

You can add user

*Permission*: Permissions let you control what users can do and see on
your site. You can define a specific set of permissions for each role.

***Modules***

*Install New Module*

*Update*

*Uninstall*

Download additional contributed modules to extend Drupal's
functionality. Regularly review and install available updates to
maintain a secure and current site. Always run the update script each
time a module is updated.

**Configuration**

**FindSim Experiments**

![](media/image3.png)**Reports**

*Available updates*

Get a status report about available updates for your installed modules
and themes.

*Status report*

Get a status report about your site's operation and any detected
problems.

*Recent log messages*

View events that have recently been logged.

*Field list*

Overview of fields on all entity types.

*Top 'access denied' errors*

View 'access denied' errors (403s).

*Top 'page not found' errors*

View 'page not found' errors (404s).

*Views plugins*

Overview of plugins used in all views.

**ModelList**

![](media/image4.png)**NonCurated**

![](media/image5.png)**Projects**

![](media/image6.png)

**FindSim Experiments**

**Create New Account by logging into main window of FindSim interface**

![](media/image7.png)The link of one time password has been sent to the
registered email.

Click on the link and change the password.

![](media/image8.png)**Menu Bar**

The menu bar appears at the top of the main window.

The Home menu otion provides general information about FindSim
interface.

![](media/image9.png)

The ExpModmap menu option provides the following sub options

a) **ExpModmap**: Experiment Model Mapping List

This list shows title of experiment performed, cells types used in
experiment, type of experiment (Dose response, Time series, Bar Chart or
Direct Parameters) and species used for generation of experimental data.

![](media/image10.png)b) **Non curated Models**

The following models are not part of the curated branch of FindSim
interface. While the syntax of the models has been verified, their
semantics remains unchecked. We are doing our best to incorporate these
models into the main curated branch as soon as possible.

c) **Upload models**

![](media/image11.png)We can create, uplaod or download TSV file by
using this option

In generation of new FindSim experiment this menu is used.

**Create FindSim form**

Title of experiment to be performed

Project: You can add name of project or disease for which model has been
generated.

![](media/image12.png)By using create FindSim Form; we will perform new
FindSim experiment.

**Experimental details**

It consists of five parts

1\. **Experimental Metadata**

Scientific data are generated by experiments or observations. In order
to be interpreted, or even accessed, they must be accompanied by
auxiliary information, ranging perhaps from the experimenter, year of
publication, name of journal and place that the experiment was conducted
to arcane calibration details. This auxiliary information constitutes
the metadata for the experiment. Notably it is likely to be more
extensive and less standardised.

Considerable effort must be made to capture all this information if the
data are to be retained for posterity or made available to a wider
community of users.

**For example**:

*Transcriber*: A Transcriber transliterates whenever possible the
original model format into the tsv format for FindSim interface.

*Organization*: National Centre for Biological Sciences

*Experiment Source*: In this tab you have to select source of
experimental data.

Experimental Source has three options a) Paper b) Inhouse c) Experiment

*Citation ID*: Foreign key identifier of the citation being extended;
For Exaple: PMID: 10486198

*Email*:
[<span class="underline">vinod.ugale@rediffmail.com</span>](mailto:vinod.ugale@rediffmail.com)

*Authors*: Eric C. Yuen and William C. Mobley

*Journal*: Experimental Neurology

**2. Experimental Contexts**

a) *Experiment Type*: This list shows title of experiment performed,
cells types used in experiment, type of experiment (Dose response, Time
series, Bar Chart or Direct Parameters), and species used for genration
of experimental data and temperature ("C).

*Include pathways*: Pathways included in experiment

*For example*: BDNF,TrKB,PLCg

*Notes*: Any additonal information about experiment; For example:
Replication of results of Pragati's paper

**3. Model Mapping**

A **mapping model** contains the information that defines the
relationships between the source and target data that you specified,
including experimental conditions, pathways invloved, items to delete,
and annotations.

In model mapping you will find these different sections:

1\. *Model Source*: It can be a local path, DOCQS (Database of
Quantitative Cellular Signaling;
[**<span class="underline">https://doqcs.ncbs.res.in/</span>**](https://doqcs.ncbs.res.in/))
or Biomodels (BioModels Database is a repository of computational models
of biological processes;
[**<span class="underline">https://www.ebi.ac.uk/biomodels/</span>**](https://www.ebi.ac.uk/biomodels/)).

2\. *File Name*: We have to select appropriate model which involves
subset for experimental data.

In this section we have to fill auxiliary information constitutes the
metadata for the experiment.

3\. *Scoring Formula*: Add the formula as:
abs((expt-sim)/(expt+sim+1e-9))

4\. *Solver:* It includes different methods of numerical analysis such
as Runge–Kutta methods; stochastic simulation; Exponential Euler Method.

5\. *Model Subset*: Select the set of group for which experiment has
been performed. For example:
kinetics/BDNF,kinetics/TrKB,kinetics/PLC\_g.

6\. Model Lookup: Write a Pathways which is taken into consideration;
For example: BDNF:BDNF/BDNF,pPLCg:PLC\_g\_p.

7\. Parameter change: Select appropriate parameter such as Conclnit,
nlint, Kf, Km, Kcat, Kb, etc. Add value for selected parameter.

**Stimuli**

*Time units*: Specify the time units as sec, milisec, microsec, nanosec,
min, hrs, days.

*Quantity units*: Specify the quantity units as M, nM, pM, uM, mM, mV,
uV, V, mA, uA, pA, number, ratio.

*Field*: Indicate the field as conc, n, conclnit, nlnit, inject, Vclamp.

*Entities*: Add the name of entity for which signalling pathway should
be identified.

In data add time and value of entities.

*Readouts*: The concentration of substrates used for conversion into
products

*Time units*: Specify the time units as sec, milisec, microsec, nanosec,
min, hrs, days.

*Quantity units*: Specify the quantity units as M, nM, pM, uM, mM, mV,
uV, V, mA, uA, pA, number, ratio.

*UseXlog*: Indicate whether Yes or No

*UseYlog:* Indicate whether Yes or No

*useNormalization*: Indicate whether Yes or No

*Settle Time*: Incubation period mentioned in research paper

*Ratio Reference Time*:

*ratio Reference Dose:*

*Ratio reference entities:*

*Model Ratio reference entities:*

**Model Layout**

Select the model containing pathways converting substrate to product to
display in model layout.

For example: Displaying synSynthMar2.xml

**FindSim Experiment Results**

File:/var/www/findsimweb/Findsim\_compute/media/uploads/synSynthMar2\_UjmpwtW.xml

(Level 3, version 1)

Score = 0.150 for
FindSim\_Yuen\_and\_Mobley\_replication\_Fig\_4\_OQSEkdh.tsv Elapsed
Time = 0.1 s time to convert 0.2167518138885498

![](media/image13.png)

**ModelSource**

**DOQCS**: The Database of Quantitative Cellular Signaling is a
repository of models of signaling pathways. It includes reaction
schemes, concentrations, rate constants, as well as annotations on the
models. The database provides a range of search, navigation, and
comparison functions.

**BioModels:** It is a repository of mathematical models of biological
and biomedical systems. It hosts a vast selection of existing
literature-based physiologically and pharmaceutically relevant
mechanistic models in standard formats. Our mission is to provide the
systems modelling community with reproducible, high-quality,
freely-accessible models published in the scientific literature.

**Runge–Kutta methods**

In numerical analysis, the Runge–Kutta methods are a family of
<span class="underline">i</span>mplicit and explicit iterative methods,
which include the well-known routine called the [Euler
Method](https://en.wikipedia.org/wiki/Euler_method), used in [temporal
discretization](https://en.wikipedia.org/wiki/Temporal_discretization)
for the approximate solutions of [ordinary differential
equations](https://en.wikipedia.org/wiki/Ordinary_differential_equation).
These methods were developed around 1900 by the German mathematicians
[Carl Runge](https://en.wikipedia.org/wiki/Carl_Runge) and [Wilhelm
Kutta](https://en.wikipedia.org/wiki/Wilhelm_Kutta).
