	1. User Authorization and Login
		1. the user will log in through a form when she opens the website address 
		2. if the user has never logged in before, she will be registered at that time
		3. the user's preferences will be retrieved and applied
		4. the user will remain logged in until either
			1. she logs out or
			2. 24 hours (expiration of token)
	2. Navigation
		1. a responsive menu will be provided as a means to get to the desired views.  
                   Main navigation categories include:
			1. Glossary
			2. Requests
			3. SME (Subject Matter Expert, hereafter referred to as Expert)
			4. Admin
			5. Profile
		2. some navigation and/or sub-navigation options will be visible only to the administrator(s)
			1. Admin views
		3. some navigation options will be visible only to the administrator(s) and Experts
			1. Expert views (except for Expert application)
	3. Views
		1. Admin
			1. Configuration
				1. this view will allow the administrator to define the instance of Glossatronic
					1. naming (must be named something other than Glossatronic) 
					2. domains
					3. glossaries
					4. languages
					5. time span within which expert peers must review/approve 
                                           (default will be set at 24 hours)
		2. Glossary 
			1. Glossary Data Table View
				1. this is the main view for all users, which will show domain terms, 
                                   their definitions and their translations.
					1. the view will support sorting by language or term
					2. the view will support filtering the data on any string of characters
					3. the view will support restriction of data to only the languages 
                                           desired by the user
			2. Glossary Data Card View
				1. this is a secondary view for just one term.  It will include 
					1. the term
					2. the definition
					3. term alternates
					4. any notes associated with the term
					5. a translation in one language
					6. In a later version it may include an image or images.
				2. the user may optionally hide the definitions and notes so that they can use 
                                   the card for study as a flash card
			3. Export View
				1. User may export glossary data in json format or csv format.  These can be 
                                   opened in most major spreadsheet programs.
		3. Profile
			1. User Preferences
				1. a user can set his preferences for sorting and filtering so that whenever 
                                   he logs in these are in place (the preferences can be changed at any time)
		4. Request
			1. Request form
				1. Terms or Translations: if a term or definition or translation is not present 
                                   in the data, a user can request that it be added or translated.
				2. Correction: if a user thinks that a term, definition or translation is 
                                   incorrect they can request a review and make a suggestion for change.
				3. Expert Volunteer: if a user wants to become an expert they may request it 
                                   from this view
			2. Requests status
				1. users can view the status of requests they have made.
				2. Experts can view the status of requests made for their language and domain
		5. Expert
			1.  Glossary Data Entry
				1. forms will be provided for Experts or administrators to add terms, 
                                   definitions and translations, which will be in pending status until either 
                                   approved by peer review or the configured time span is completed with no 
                                   review.
 			2. Expert Approval form
				1. administrators can review and approve Expert applications 
			3. Expert request list
				1. each Expert will be able to view a list of requests that pertain to their 
                                   domain and language.  An expert may  "claim" a request to take appropriate 
                                   action and (if applicable) request peer review.  
			4. Expert peer review
				1. upon the addition or edit of a term definition or translation the pertinent 
                                   experts must have the opportunity to review within 24 hours (or the limit 
                                   configured by the administrator) before the data goes live.
		
	
