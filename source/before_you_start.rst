.. _chap_before_you_start:

****************
Before you start
****************

In order to run AWI-CM3 or AWI-ESM3 a few steps must be taken that are outlined here. Some of them are optional others are not.

Licencing
=========

Which of these apply to you depends on which components your setup contains. See :doc:`model_family` if you are not sure what you are running.

Every setup needs:

- **OpenIFS**: from v3.5.0 on, and in the ``develop`` versions, OpenIFS is 48r1.1, which ECMWF releases as open source under Apache-2.0, with no registration. Up to v3.4 it is an earlier OpenIFS release that still falls under the ECMWF OpenIFS licence, so for those versions your research institute or university needs a valid licence. ECMWF issues it free of charge, but only to institutions, not to individuals. https://confluence.ecmwf.int/display/OIFS/Request+OpenIFS+license
- **FESOM2**: no action needed. The repository ships a GPL-3.0 text as ``LICENSE.txt`` and an LGPL-3.0 text as ``COPYING.LESSER.txt``, and states nowhere which of the two governs, so ask the FESOM2 developers if you need to be certain. https://github.com/FESOM/fesom2
- **OASIS3-MCT**: LGPL, no registration. http://www.cerfacs.fr/oa4web/oasis3-mct_4.0/oasis3mct_UserGuide/node5.html
- **XIOS**: CeCILL v2, no registration. AWI-CM3 v3.0 has no IO server, every later version does. http://forge.ipsl.jussieu.fr/ioserver/browser/XIOS/trunk/Licence.txt

AWI-ESM3 and both its variants add:

- **LPJ-GUESS**: Mozilla Public License 2.0, downloaded from Zenodo, with no agreement to sign. The developers ask that you notify them by email once you have it, so they can pass on updates and bug fixes. https://web.nateko.lu.se/lpj-guess/download.html

AWI-ESM3-is adds:

- **PISM**: GPL-3.0, no registration. https://github.com/pism/pism
- **dEBM**: MIT, no registration. https://github.com/ukrebska/dEBM

AWI-ESM3-cc adds:

- **REcoM**: Apache-2.0, no registration. https://github.com/RECOM-Regulated-Ecosystem-Model/REcoM

.. _sec_source_access:

Getting access to the source code
=================================

There is no public download of AWI-CM3 or AWI-ESM3 yet. One is planned for the tagged releases. Until then the source sits in access-restricted repositories on two GitLab servers, and which ones you need depends on the version:

- **Up to v3.3**: everything comes from the ``ec-earth`` group on https://gitlab.dkrz.de.
- **From v3.4 on**: OpenIFS 48r1, OASIS3-MCT 5 and LPJ-GUESS 4.1 are repositories we share with EC-Earth 4, and they live on the EC-Earth development platform at SMHI, https://git.smhi.se. XIOS and the remaining pieces still come from https://gitlab.dkrz.de, so you need both accounts.

Being approved may take days on both servers, so start both requests at the same time rather than one after the other.

DKRZ GitLab
-----------

1. Register an account at https://gitlab.dkrz.de. You do not need a DKRZ compute project or a Levante login for this.
2. Email Jan.Streffing@awi.de or Christian.Stepanek@awi.de with your GitLab user name and your institute, and ask to be added to https://gitlab.dkrz.de/ec-earth.

SMHI development platform
-------------------------

This is the same procedure EC-Earth 4 users follow, described in the `EC-Earth 4 getting started guide <https://ec-earth-4-docs.readthedocs.io/en/v4.1.4/getting_started/getting_started.html#getting-access-to-the-development-platform>`_. In short:

1. Fill in the sign-up form at https://hive.smhi.se/index.php/apps/forms/s/iTJSPdkW3kocnJ2sWRgirFRN. You get an invitation email with the next steps.
2. Log in at https://git.smhi.se. Every login asks for a time-based one-time password (TOTP), and only one device can hold it at a time. If you change phones, email servicedesk@smhi.se and ask them to remove the old TOTP; you are asked to set up the new device on your next login.
3. Go to https://git.smhi.se/ec-earth and click ``Request access``. The EC-Earth user management team reviews the request and enables you within a few days.

Being able to log in is not the same as having access. Until step 3 is approved, GitLab answers a clone as if the repository did not exist, which looks like a typo in the URL and is not:

.. code-block:: text

  remote: The project you were looking for could not be found or you don't have permission to view it.

SMHI's own rule is that your institute must be a member of the EC-Earth consortium as well as hold an OpenIFS licence. If yours is licensed but not in the consortium, contact Jan.Streffing@awi.de or Christian.Stepanek@awi.de before you fill in the form.

Checking that it worked
-----------------------

``esm_master`` clones several repositories per install and stops at the first one it cannot read. Test your access by hand first, which asks once per server and fails in seconds:

.. code-block:: bash

  git ls-remote https://gitlab.dkrz.de/ec-earth/xios-2.5.git | head -1
  git ls-remote https://git.smhi.se/jan.streffing/oifs48r1.git | head -1

Each should print one commit hash followed by ``HEAD``. To stop git asking for your password on every clone during an install, set up a credential helper as described in the `EC-Earth git tips <https://ec-earth-4-docs.readthedocs.io/en/v4.1.4/tips_and_tricks/git.html#avoid-repeating-your-password>`_.

Supported HPCs
==============
While the model can be run on a home computer, it is more commonly used on high performance computers. Supported here means that esm_tools knows the machine, names an input pool for it and ships runscripts for it:

- **Levante** (DKRZ): the current versions (v3.4 and v3.5), including AWI-ESM3-cc and AWI-ESM3-is.
- **Albedo** (AWI): the current versions (v3.4 and v3.5), including AWI-ESM3-cc and AWI-ESM3-is.
- **blogin** (NHR@ZIB, Berlin): AWI-CM3 v3.4.3 and AWI-ESM3 v3.4.2 and v3.4.3, nothing from v3.5 yet. There is no shared input pool on blogin yet, so ``pool_dir`` points at the copy the port was tested with.

Aleph has runscripts only for versions up to v3.1 and has not been brought forward to OpenIFS 48r1. JUWELS, which carried versions up to v3.3, was shut down in November 2026. Simulations at other computing centers may require a bit more setup work (environment, library & compiler settings, download of inital & boundary conditions as well as meshes). To ensure that on your HPC system the library toolchain for AWI-CM3 and AWI-ESM3 is installed with the required options and library versions, we suggest to use: https://github.com/AWI-ESM/install_libs
