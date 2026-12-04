=== Tangible Blocks ===
Stable tag: trunk
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
License: GPLv2
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Tags:



== Description ==



== Installation ==

1. Install & activate in the admin: *Plugins -&gt; Add New -&gt; Upload Plugins*

== Changelog ==

== Changelog ==

= 4.3.5 =

Release Date: 2026-12-04

- Security:
  - Ajax: Logic - Use hash to validate requests and do not render values (CVE-2026-141050)
  - Update internal dependencies

= 4.3.4 =

Release Date: 2026-11-30

- Improve PHP 8.5 and 8.6 compatibility
- Security:
  - Render: Improve escaping of JSON values
  - Ajax: Pagination - Sanitize page attribute (CVE-2026-120476)
  - Form: Create - Improve sanitization for array values (CVE-2026-118234)
- Development:
  - Tests: Run existing tests on PHP 8.6 as well

= 4.3.3 =

Release Date: 2026-10-07

- ACF Group loop: Fix acf_ fields returning empty
- Improve support for templates with HTML entities when rendering from an ajax request
- Security:
  - Pagination: Sign the full template of paginated loops in ajax requests
  - Table: Improve handling of attributes that rely on user input
- Development:
  - Tests: E2E - Improve ajax requests coverage

= 4.3.2 =

Release Date: 2026-09-17

- Math tag: Fix fatal error on wrong number of function arguments
- Security: Fields - Fix XSS in ajax error response (CVE-2026-82123)

= 4.3.1 =

Release Date: 2026-09-11

- Admin: Welcome notice - Add nonce verification when dismissing
- WordPress:
  - Update Tested up to version to 7.1
  - Make sure plugin meets required standards

= 4.3.0 =

Release Date: 2026-09-03

- ACF Group loop: Support group field values returned as arrays
- Field tag: Fix field=label and other ACF choice-field subfields
- Format tag: Ignore non-numeric length/offset values instead of a fatal error
- Loops: Improve post and user query performance by reducing database requests
- PaginateButtons tag: Fix scroll_top and scroll_animate attributes
- Performance: New optional feature to compile L&L templates to PHP for faster rendering (requires opcache)
- Security:
  - Table: Validate requests with a signed hash (CVE-2026-16960 - Thanks Philipp Doblhofer for the report!)
  - Sortable post types: Restrict ajax action to admin users
- Development:
  - Tests: E2E - Cover AJAX permissions with tests
  - Tests: Run existing tests on PHP 8.4 as well
  - Workflows: Extend tests support

= 4.2.6 =

Release Date: 2026-06-08

- Editor: Save - Add missing capability check in the AJAX action
- FieldGroup tag: Start support of ACF and Tangible Fields
- Form:
  - Capture any unexpected output while processing form
  - Correct enqueue path
- WP Grid Builder: Improve facet integration with support for User Queries; Thanks to @zackpyle!

= 4.2.5 =

Release Date: 2025-08-26

- File and Gallery control types: Improve enqueue WP media uploader to support all contexts: site frontend, admin, and login page. Fixes related issue with featured image in classic editor

= 4.2.3 =

Release Date: 2025-06-11

- ACF Repeater: Improve support for sort/filter by field
  - Translate internal keys used by ACF to actual field names
  - For field value comparison, ACF Date field is in format "Y-m-d" and DateTime field is "Y-m-d H:i:s"

= 4.2.2 =

Release Date: 2025-04-25

- Object cache: Support inline templates by not prepending metadata comment to cached content

= 4.2.1 =

Release Date: 2025-04-21

- Atomic CSS: Utility classes and variables compatible with Tailwind v4
- Attachment loop type
  - Add field "audio" for audio file metadata from ID3 tags
  - Add field "filepath" for path to file
- Editor: Improve passing language definition of closed tags to formatter
- Elandel (template language in TypeScript): Start Expression and Interactivity modules
- Enable by default new features that reached stability; Can be deactivated in settings page
  - Elementor integration: Use new code editor based on CodeMirror 6
  - Object cache for parsed and pre-processed templates
- Export page: Improve select template types for L&L and Blocks
- Field tag: Support "." dot syntax for subfields (object/array/loop)
- Gutenberg integration: Improve enqueue editor assets in iframe
- Improve compatibility with PHP 8.4
- Improve development setup and tests for supported PHP versions with Docker and wp-env; end-to-end tests with Playwright; and running tests on plugin zip archive before publish
- Layout template type: Improve loading logic to pass through redirects
- REST API: Improve compatibility with Checkview
- Start new features: Content Structure and Form templates; ACF Extended integration; Tangible Fields integration
- WP Grid Builder facet integration with support for pagination; Thanks to @zackpyle!
