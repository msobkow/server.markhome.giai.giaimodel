server.markhome.giai.giaimodel - Guided Intelligence Architecture Implementation v1.1.42 Business Application Models

Copyright (c) 2016-2027 Mark Stephen Sobkow (mark.sobkow@gmail.com)



DOWNLOAD AND INSTALLATION INSTRUCTIONS

You can download the latest release of the models at https://github.com/msobkow/server.markhome.giai.giaimodel/releases/, and see a copy of these download and installation
instructions at https://github.com/msobkow/server.markhome.giai.giaimodel/.

Once your have downloaded the latest release of the models, extract the contents of the archive somewhere on your system, you can either modify or add a new model entry in
your $HOME/.msscfrc configuration file. I recommend adding the latest release extract of the models as the primary set of models to search, and moving existing model references "down"
by adding an increasing suffix of "1, 2, ... n" to the model reference resource names.  You can also add your own project's model directory as the primary model directory to search, pushing down
this and the other model refences.  Once you've resolved a moderately old copy of the security model in force for your organization, there really is no need to retain older model definitions
or knowledge base definitions and runtime versions unless you have disk to spare and are interested in seeing how the code produced by the fractal processing changes over time.



OTHER SOURCE PROJECTS OF NOTE

There are several sub-projects to GiAI 1.1.42:

	https://github.com/msobkow/server.markhome.giai.giaiinstaller - The installer for the GiAI 1.1.42 runtime, which incorporates the Yorkton Code Fractal 2.13.42 executable and 1.1.42 giaimodel and giaikb driver data
	https://github.com/msobkow/server.markhome.giai.giaiycf - The project that creates the Yorkton Code Fractal 2.13.42 executable bundled with this installer.
	https://github.com/msobkow/server.markhome.giai.giaikb - The knowledge base that defines the fractal code produced by YCF 2.13.42.
	https://github.com/msobkow/server.markhome.giai.giaimodel - The schema Business Application Models that define the schemas of GiAI 1.1.
	https://github.com/msobkow/server.markhome.giai - The main GiAI 1.1.42 project source, including the top-level giai-core sub-project module.



LICENSE INFORMATION ABOUT THE MODELS

The GiAI 1.1.42 Security and InterNet Business Application Models (BAMs) are licensed under the Apache 2.0 license so that the user of the GiAI tool chain can craft projects under
any License they choose provided it requires nothing more than the base security and internet schema models in combination with the giai-core GNU Library General Public License Version 3.0
or later Licensed foundational object and interface implementations assumed by the fractally defined code base.

The GiAI 1.1.42 BusModel, GiKb, and GiAIIntel schema Business Application Models are licensed under the GNU General Public License version 3.0 or later with classpath exception,
or under a Commercial License purchased from Mark Stephen Sobkow by contacting him at mark.sobkow@gmail.com and negotiating terms to cover your legal requirements for your product
and tool development plans, arrange payment using Canadian legal currency transfer facilities, and receive your customized Commercial License granting permission to extend and
enhance the GNU GPL 3.0 or later licensed code base that comprises one or more of those components, or the giai-core GNU Library General Public License code base itself.

In the event that you purchase a Commercial Development License, your License will be terminated if your organization distributes the application source
code externally, allows external users to access the resulting applications, or the organization is rebranded, merged, or restructured, or if you violate
International or Canadian Legal Restrictions on Software Development and Deployment.

In the event that you purchase a Commercial Distribution License, your License will be terminated if your oganization is rebranded, merged, or restructured.

In the event that you purchase a Transferrable Commercial License, your License is only terminated if your organization develops or produces illegal software
tools and technologies according to International Treaty Law, or Laws of the Country of Canada, in accordance with the legal restrictions on Canadian Application
Source Code Development, Deployment, and Distribution.

Any one of these Licenses comprises your organization's "License". You may not use these files nor derive variations of them except in compliance with the
License or Commercial License applicable to the source code files in question.

Samples of the Commercial License permission grants are available at the following URL.  You should also have received samples of the commercial licenses with
this module of application code or configuration and driver data.

	https://msobkow.github.io/mark-stephen-sobkows-licenses/
	file:sample-giai-v1_1-ethical-development-license.txt
	file:sample-giai-v1_1-ethical-deployment-license.txt
	file:sample-giai-v1_1-ethical-distribution-license.txt
	file:sample-giai-v1_1-transferrable-ethical-license.txt

but do not actually grant any permissions to your organization as they have not yet been negotiated for, paid for, or delivered to your organization; they are
only examples of what permissions the Commercial Licenses grant.

You may obtain a copy of the General Public License at:

	http://gnu.org/

Unless required by applicable law or agreed to in writing, software distributed under the Licenses is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
either express or implied, unless required by International Law and Treaty Agreements with Canada as a Signatory as interpreted by the International Criminal Court, the Canadian
Constition, the Canadian Charter of Rights, or Canadian Federal Law as interpreted by our Supreme Court of Canada.  See the Licenses for the specific language governing permissions
and limitations under the Licenses.

If you wish to modify and use this code without publishing your changes, or integrate it with proprietary code, please contact Mark Stephen Sobkow
for a commercial license at mark.sobkow@gmail.com.

SPDX-License-Identifier: GPL-3.0-or-later
SPDX-License-Identifier: Apache-2.0-or-later
SPDX-License-Identifier: LicenseRef-sample-giai-v1_1-ethical-development-license
SPDX-License-Identifier: LicenseRef-sample-giai-v1_1-ethical-deployment-license
SPDX-License-Identifier: LicenseRef-sample-giai-v1_1-ethical-distribution-license
SPDX-License-Identifier: LicenseRef-sample-giai-v1_1-transferrable-ethical-license
