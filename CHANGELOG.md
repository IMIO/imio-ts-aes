Changelog
=========

3.8.2
----------------

- [PP-801] Changed: the invoices page and the "Payer une facture" form read the overview and payable endpoints and pay reminders as well as invoices (forms started before keep paying).
- [PP-814] Changed: the payment date sent to iA.AES by the "Payer une facture" workflow is the bank transaction date instead of the day the payment is encoded.

3.8.1
----------------

- [PP-672] Added: message and blocked submission in the "Journées pédagogiques" form when no pedagogical day is offered.
- [PP-809] Changed: the manual amount form and button are hidden in the finalisation workflow when the amount calculation fails.
- [PP-810] Changed: the three days deadline alert of the plains workflow is displayed as a warning instead of an error.
- [PP-820] Changed: increase homepage_data timeout and add force async on pp_acitivites.
- [PP-824] Changed: the "M'enregistrer en tant que parent" form shows a success alert with a "Voir mes enfants" button instead of redirecting.
- [PP-826] Changed: the "Recherche du parent", "Création du parent" and "Enregistrement validé" statuses of the parent registration workflow are hidden from the user.
- [PP-827] Changed: parent search now filter on partner_type.

3.8.0
----------------

- [PP-706] Added: registration priorities and school options in plains workflow.
- [PP-706] Changed: plains registration is conditioned on priorities and the child's school (named computed fields for the access rule).
- [PP-744] Added: "Archivé" status and "Archiver" global action on error statuses (not offered from end-of-processing statuses).
- [PP-744] Changed: "Erreur - deux enfants trouvés" status colour is now red.
- [PP-792] Added: "Assignation montant" status (back-office only) with automatic jumps to cart addition or registrations closing; bank transfer and "Valider le montant" choice go through it.
- [PP-792] Changed: use montant_a_payer as amount in the add-to-basket webservice call and in the AES payment, with a guard on empty amount.
- [PP-792] Changed: explicit closing email when no payment is required; requests already waiting or in error keep working when encoding the payment.
- [PP-796] Added: transaction and payment ids fields, displayed and sent to AES, in finalisation, school meals, miscellaneous activities, "Portefeuille" and "Payer une facture" workflows.
- [PP-796] Changed: decimal amount to pay allowed (displayed with decimal:2) in finalisation, school meals and miscellaneous activities workflows.

3.7.4
----------------

- [PP-794] Fixed: Use receiver function instead of hard-declared role.

3.7.3
----------------

- [PP-793] Fixed: the "Documents à télécharger" cell no longer calls a dummy url, which logged two errors on every page load.
- [PP-746] Added: start and end dates of plains registrations in feedbacks.

3.7.2
----------------

- [PP-781] Fixed: delete 2 old files wscall.
- [PP-769] Added: check connection cell
- [PP-780] Fixed: remove pedagogical days reference from wednesday afternoon unregistration form
- [PP-776] Changed: parent registration form redirection to children page

3.7.1
----------------

- [PP-763] Added: two redirects when the "Enregistrer un enfant" workflow is done.
- [PP-764] Fixed: redirect url of the "M'enregister en tant que parent" workflow.
- [PP-765] Changed: interchange doctor first name and last name in the "Fiche santé" form.
- [PP-766] Added: redicrect to origine when the "Fiche santé" workflow is done".

3.7.0
----------------

- [PP-762] Added: push notifications for meals/plains payment reminders, cancellations, confirmations, invoice payment and registration finalization reminder.
- [PP-748] Changed: use message_historique templates for parent-facing history comments.(See imio-teleservices-templatetags)
- [PP-754] Changed: rework of "Portefeuille" page to show available/blocked balance. (See imio-publik-themes)

3.6.0
----------------

- [PP-757] Added: usage of optional filter on children list by invoiceability of the connected user

3.5.1
----------------

- [PP-756] Changed: Manual cancellation for navette use id plaine instead of name

3.5.0
----------------

- [PP-704] Added: dynamic and static filters on dates for pedagogical days and wednesday afternoon
- [PP-728] Changed: Remove access to global action "Suppression" in workflow".
- [PP-728] Changed: add support-imio to debug actions.

3.4.2
----------------
- [PP-730] Changed: Improve display of finalisation form's alert messages.
- [PPBDC-1151] Added: amount as treatment data in plains finalisation.
- [PPBDC-1152] Added: mention of children names and firstnames in finalisation payment requests.

3.4.1
----------------
- [PP-730]: Fixed: typo.

3.4.0
----------------
- [PP-730] Added: field to declare all siblings registered in plains finalization form, conditioned on degressive pricing option.
- [PP-723] Fixed: redirect links in inscriptions workflows (health sheet, plains, school meals).
- [PP-723] Fixed: broken button and encoding in school meals waiting for payment message.
- [PP-723] Fixed: empty bullets in plains registration confirmation listing.

3.3.0
----------------
- [SUP-52531] Changed: Waiting for payment's color in plain's registration card is set to yellow for consistency
- [SUP-52532] Added: agent can now communicate through "En attente de virement" and "Inscription clôturée" status.
- [SUP-52534] Added: user email is put into treatment data.


3.2.2
----------------

- [PP-722] Added: WSCall to get activity category id by activity on portal.
- [PP-722] Update: form to use new WSCall.
- [PP-722] Update: workflow to use updated endpoint compute.

3.2.1
----------------

- [PP-721] Added: send child_registration_line for school-meals payment endpoint.
- [MISC] Fixed: change direct role reference to function inside school-meals WF.

3.2.0
----------------

- [PPBDC-1146] Added: new plain's finalisation option to accept free communication
- [PPBDC-1147] Changed: feedback test about preinscriptions

3.1.2
----------------

- [PP-700] Fixed: some informations and feedbacks about balance in school meals registrations

3.1.1
----------------

- [PP-688] Fixed: generic activities cancellation's feedbacks.
- [PP-689] Fixed: generic activities cancellation's webservice url.
- [PP-690] Fixed: add missing filter parameters to get generic activities registrations

3.1.0
----------------

- [PP-675] Changed: demarche Enregistrement parent - workflow
add update parent in AES if TS informations are differents

3.0.2
----------------

- [PP-661] Added: fetch form for pages construction

3.0.1
----------------

- [PP-602] Removed: form-pp-desinscription-journee-pedagogique.wcs
 
3.0.0
----------------

- [PP-570] Add: wallets
- [PP-577] Add: invoices
- [PP-571] Add: pedagogical days
- [PP-646] Add: wednesday afternoon

2.2.12
----------------

- [SUP-44639] Changed: Use parent from compute amount to create reserved balance and payment in school meals.

2.2.11
----------------

- [PP] Added: Information for parents about handling of disease fields block.
- [PP] Added: Manual jump on "Inscription aux plaines" status in "Plaines de vacances" workflow.

2.2.10
----------------

- [PP-559] Removed: obsolete comment field displayed in form when being registered child that already exists.

2.2.9
----------------

- [PP-556] Added: network error management in workflow Plaines de vacances.
- [PP-556] Changed: global action to delete Plaines de vacances request requires confirmation.

2.2.8
----------------

- [TELE-2025] Updated: remove passerelle_imio_aes_meal from aes.py.
- [TELE-2025] Updated: remove passerelle_imio_aes_health from aes.py.

2.2.7
----------------

- [PP-543] Fixed: send less notifications when updating parent or child.
- [PP-542] Added: before-after view when updating parent or child
- [SUP-41515] Use non-global automatic jump with expiration
- [PP-60] Improve roles definition and usage
- [SUP-41821] Fix message in delayed payment.

2.2.6
----------------

- [PP-535] Replace allergies, diseases and medications fields with fields blocs

2.2.5
----------------
- [PP-534] Fix mode on automatic jumps.

2.2.4
----------------

- [MPP-516] Remove condition on autojump after encoding plain's registrations payment.
- [MPP-505] Fix typo in healthsheet
- [MPP-510] Set payment regie as optionnal in repas scolaires

2.2.3
----------------

- [AES-1793] Split payments over activity categories and invoiceable parents.

2.2.2
----------------

- [MPP-508] Fixed: emails in meals registration form.


2.2.1
----------------

- [SUP-38775] Fixed: Jump directly to registration for meal forms when payment isn't online.
- [TELE-1939] Fixed: Message about balance in meal form.
- [TELE-1939] Fixed: WSCall used to set message about balance in meal form.

2.2.0
----------------

- [MPP-149] Added: epayment on school meal registrations

2.1.3
----------------

- [SUP-37102] Added: action form in finalization to unblock a time out on amount computing

2.1.2
----------------

- [MPPNIVA-11] Updated: redirect navette.

2.1.0
----------------

- [MPPNIVA-11] Added: redirect navette.

2.0.2
----------------

- [SUP-36966] Added: e-mail to notify parent when is finalisation is waiting for payement.
- [SUP-36966] Updated: alert message when the amount to be paid is in error.

2.0.1
----------------

- [SUP-36842] Fixed: Meal registrations feedback by e-mail
- [MPP-483] Fixed: links in workflows

2.0.0
----------------

- [MPP-391] Updated: manage invoiceable parents
- [MPP-478] Added: parent as parameter for menu
- [MPP-467] Added: fields block for files
- [MPP-467] Added: form and workflow for becoming invoinceable
- [MPPNIVA-9] Added: webservice call for parent data
- [MPPNIVA-10] Added: form for parent updates of his own data
- [MPPNIVA-9][MPPNIVA-10] Added: workflow for updating parent and child data
- [MPP-466] Updated: desinscription meal, take into account current parent
- [MPP-466] Updated: workflow inscription meal, list of inscription
- [MPP-466] Updated: form inscription and desinscription meal protect for parents not invoinceable
- [MPP-482] Updated: workflow fiche and finalisation plaine link fiche and finalisation

1.11.8
----------------

- [MPP-467] Added: form and workflow to become invoiceable for a parent

1.11.7
----------------

- [MPP-474] Updated: form repas scolaire: with warning message if the child is already registered to the meal

1.11.6
----------------

- [TELE-1606] Changed: Condition python in Django for datasources in form-pp-plaines-de-vacances.wcs
    - updated: xml
- [TELE-1606] Changed: Condition python in Django for datasources
  workflow-portail-parent-fiche-d-inscription-aux-plaines.wcs

1.11.5
----------------

- [TELE-1872] Changed: Condition python in Django for datasources in fiche santé
    - updated: xml
- Add datasource autre for add in other datasources and keep it last item

1.11.4
----------------

- [TELE-1872] Changed: Condition python in Django for préremplissage repas

1.11.3
----------------

- [TELE-1872] Changed: Condition python in Django for workflow-portail-parent-finalisation-des-inscriptions.wcs
    - Updated: xml workflow-portail-parent-finalisation-des-inscriptions.wcs

1.11.2
----------------

- [TELE-1606] Changed: Condition python in Django

1.11.1
----------------

- [TELE-1606] Changed: Datasource in python transform in JSON

1.11.0
----------------

- [MPP-464] Fixed: first contact sending to passerelle
- [MPP-463] Added: child's name in healthsheet's form
- [MPP-463] Added: display child's level and school implantation for agents in school meals context
- update healthsheet, pp-repas-scolaires and pp-desinscription-repas-scolaires forms and workflows

1.10.1
----------------

- [MPP-454] Changed: error message if current child's school isn't checked in school implantation in pp-repas-scolaires
  form options

1.10.0
----------------

- [MPP-454] Added: Block parent in school meal form if some schools are checked in form options and selected child's
  school isn't included

1.9.2
-----------------

- [MPP-453] Added: details about failed parent's structured communication's get
- [MPP-453] Added: action to resume plain's finalization after a failed parent's structured communication's get

1.9.1
-----------------

- [MPP-450] added: message that notify user if locality and zipcode are unmatching

1.9.0
-----------------

- [MPP-444] send other allergies to iA.AES
- [MPP-444] send other diseases to iA.AES
- [MPP-444] fix display condition of other allergies field
- [MPP-444] get contextual allergies from iA.AES
- [MPP-444] get contextual diseases from iA.AES

1.8.3
-----------------

- [MPPNIVA-3] fixed: remove default contact id when no contact are mentioned in healthsheet form

1.8.2
-----------------

- [MPP-440] added: prefill doctor's fields

1.8.1
-----------------

- [MPP-439] added: alert message about medication condition

1.8.0
-----------------

- [MPPVERA-5] added: possibility to manually validate AES calculated amount for bank transfer

1.7.6
-----------------

- [MPP-431] fixed: test "not_specified" in swim instead of swim level

1.7.5
-----------------

- [MPP-435] Removed: healthsheet self medication data sending to passerelle
- [MPP-435] Changed: prefilling and choices of has medication healthsheet field
- [MPP-434] Fixed: prefilling of disease gravity and treatment healthsheet fields
- [MPP-437] Fixed: display condition on intervention nature healthsheet field
- [MPP-433] Added: failed structured communication request management

1.7.4
-----------------

- [MPP-431] Added: alert if user leaves not specified fields in healthsheet

1.7.3
-----------------

- [MPP-413] Fixed: manage mandatory and optional authorizations separatly

1.7.2
-----------------

- [MPP-413] Fixed: do not display authorizations fields if there is no authorizations from iA.AES

1.7.1
-----------------

- [MPP-413] Added: management of optional and mandatory authorizations

1.7.0
-----------------

- [MPP-424] Added: comment about additional informations in healthsheet
- [MPP-415] Changed: arnica's label in healthsheet
- [MPP-393] Changed: default functions roles
- [MPP-425] Changed: contact's label in healthsheet
- [MPP-415] Added: bike, glasses, hearing_aid, nap, weight and emotional_support in healthsheet
- [MPP-418] Added: allergy treatment
- [MPP-418] Fixed: allergy consequences
- [MPP-419] Added: mutuality in healthsheet
- [MPP-413] Added: authorizations in healthsheet

1.6.0
-----------------

- [MPP-405] Added: send user uuid to passerelle, to construct homepage
- [MPP-405] Changed: update combo settings

1.5.0
------------------

- [MPP-403] Added: fetch parent's plain's structured communication
- [MPP-404] Added: default complementary infos
- [MPP-401] Added: list of plains in feedback at the end of registrations finalization
- [MPP-421] Changed: payment instructions mail object

1.4.3
------------------

- [MPP-420] Fixed: failed parent self-registration can be regularized
- [MPP-407] Fixed: set unsuccessful plains registrations status as final

1.4.2
------------------

- [MPP-383] Fixed: failed parent adding to child can be regularized

1.4.1
------------------

- [MPP-383] Fixed: manage error if adding parent to child fails"

1.4.0
------------------

- [MPP-386] Added: agent-manageable options to lock plains registration to local citizens
- [MPP-384] Fixed: warn user about 3 days cancelation if bank transfer is activated

1.3.3
------------------

- [MPP-385] Updated: ask for user's phone number
- [MPP-384] Changed: cancel plain reservations after 3 days without validation also if bank transfer is configured

1.3.2
------------------

- Changed: deadline for meal unregistration can now be current day

1.3.1
------------------

- [MPP-382] Removed: combo agent site structure

1.3.0
------------------

- [MPP-362] Added: alert before registration cancellation when parent does not pay

1.2.0
------------------

- [MPP-364] Added: meal unregistration deadline [nhislaire]

1.1.0
------------------

- [MPP-340] Changed: New meal calendar [nhislaire]
- [MPP-341] Add: meal unregistration [nhislaire]

1.0.0
------------------

- Rebase all portal [nhi]

0.2.37
------------------

- [MPP-188] Fixed: Use Django syntax to prevent evaluation errors [dmshd]

0.2.36
------------------

- Fixed: regie_id when manual amount is used

0.2.35
------------------

- Added: aes-enfant json datasource
- Added: implantations-scolaires json datasource
- Updated: meal registration form and workflwo to use new datasources
- Removed: old implantations-scolaire python datasource

0.2.34
------------------

- Added : Send an email to portal agent when parent unsubscribe their child from meals [nhi]
- Added : Alert to user if his unsubscribe child to meals request was successful [nhi]
- Fixed : email to parent when they unsubscribe their child from meals [nhi]
- Fixed : condition in register child to meals [nhi]
- Fixed : typo in parent registering workflow [nhi]

0.2.33
------------------

- Send mail to submitter if free up places
- check if child exist directly in form and display error
  [nhi]

0.2.32
------------------

- set author to iA.Téléservices team
- set version in setup.py
- use iateleservicesCreateDeb pipeline function
- set install path in jenkinsfile
  [nhi]

0.2.31
------------------

- add -k option to curl to avoid SSL problems
  [dmu]

0.2.30
------------------

- Fix error in form inscription aux repas
- Fix date in form inscription aux repas feedback
  [nhi]

0.2.29
------------------

- Remove deprecated forms and wfs
  [nhi]

0.2.28
------------------

- Use empty list instead of nonetype if parent try plain's registration without child
  [nhi]

0.2.27
------------------

- Define regie in form option
  [nhislaire]

0.2.26
------------------

- Mention "municipality's site" instead of "school's site" for social media authorisation
  [nhislaire]

0.2.25
------------------

- change message if registering child already exist
  [nhislaire]

0.2.24
------------------

- fix: does child take medication field in healthsheet
  [nhislaire]

0.2.23
------------------

- add not aes-linked fields from medical autorisation, rgpd and covid in healthsheet
  [nhislaire]

0.2.22
------------------

- auto import new info cells
  [nhislaire]

0.2.21
------------------

- add custom info-cell
- get blood type from aes
- fix get healthsheet webservice
  [nhislaire]

0.2.20
------------------

- send first mail to user only if epayment
- reformulate registration's error last status
  [nhislaire]

0.2.19
------------------

- remove message about preselected plains
  [nhislaire]

0.2.18
------------------

- adapt message about preselected plains to be always displayable
  [nhislaire]

0.2.17
------------------

- display full month in plain registration summaries
- display info message about preselected plains, just above them, in form
  [nhislaire]

0.2.16
------------------

- fix text in no more places status
- display theme and monday's date in summary
- display limit before free up places in summary mail when epayment
  [nhislaire]

0.2.15
------------------

- send parent's phone number to AES during his registration
  [nhislaire]

0.2.14
------------------

- completing display registering's validation from AES
  [nhislaire]

0.2.13
------------------

- fix commentaires in mail
  [neslva]

0.2.12
------------------

- fix slug to Fiche santé in Inscrire mon enfant à une plaine
  [nselva]

0.2.11
------------------

- fix validations message in plain's registration
  [nhislaire]

0.2.10
------------------

- rework validations messages in plain's registration
- always display a message if child's registration to plains fails
  [nhislaire]

0.2.9
------------------

- do not loop in validation if an error occurs
  [nhislaire]

0.2.8
------------------

- allow no validation when a parent encodes a new doctor
- simplify workflow healthsheet
- add other payment means after default online one
  [nhislaire]
- add bank transfer as a default payment mean
  [nselva]

0.2.6
------------------

- add missing wscall get children by parent nrn
  [nhislaire]

0.2.5
------------------

- fix get_avalaible_plaines category name's option
  [nhislaire]

0.2.4
------------------

- manage in/out town's pricing
  [nhislaire]

0.2.3
------------------

- update form and wf register child to plains
  [nhislaire]

0.2.2
------------------

- use parent's nrn to get his children in forms healthsheet and register my child to an activity
- display service jeunesse mail if a plain is complete for register into a waiting list
  [nhislaire]

0.2.1
------------------

- add wscall get available plaines to use passerelle method get plaine v2
- fix : remove extra dash in imio indus deploy option
  [nhislaire]

0.2.0
------------------

- add adapted package to publik's industrialisation
  [nhislaire]

0.1.9
------------------

- use parent's RN instead of his mail in combo settings
- rename healthsheet's questions datasource reference in healthsheet workflow
- add passerelles if missing
  [nhislaire]

0.1.8
------------------

- Add aes_doctors datasource
- Use dynamic urls
- Use wscall instead of action webservice
- Redirect user to healthsheet after child registration
  [nhislaire]

0.1.7
------------------

- use parent national number instead of mail
- check if parent or child are existing with their national number
- let the agent notifying a demand as regularized
- overall updates from Chaudfontaine and staging2
  [nhislaire]

0.1.6
------------------

- init buster branch that will become master later and adapt Jenkinsfile for Debian Buster (nexus)
  [dmuyshond]

0.1.5s
------------------

- do not use a webservice if we are in the form factory for "Inscrire mon enfant aux repas"
  [nhislaire]
- fix python datasource in field Menu "Inscrire mon enfant aux repas"
  [nhislaire]

0.1.5r
------------------

- Remove character used to comment an line
  [nhislaire]

0.1.5q
------------------

- Replace the last imio-town-street by imio-ts-aes in readme
  [nhislaire]
- Fix syntax error in changelog
  [nhislaire]
- Refactor datasources deployement
  [nhislaire]

0.1.5p
------------------

- Replace imio-town-street by imio-ts-aes in readme
  [nhislaire]
- Remove existing alphanumeric IDs for roles in WF
  [nhislaire]

0.1.5n
------------------

- Remove aes_test_menu and adapt aes_get_menu to call good endpoint if form is in test mode or not.
  [boulch]

0.1.5m
------------------

- Meals form : Use wscalls to get meals menu (instead of named datasource). There is now a new "test" option on the form
  [boulch]
- Add 2 new wscalls (get meals menu and test meals menu)
  [boulch]
- Meals workflow : Fix webservice calling + add wf variable to add a "test" form option.
  [boulch]

0.1.5l
------------------

- CHANGES.rst init
  [dmuyshond]
