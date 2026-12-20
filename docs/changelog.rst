Changelog
=========

- :support:`-` Build with ``flit_core``, the PyPA build backend, instead of ``uv_build``, so the sdist and wheel carry the ``LICENSE`` file

- :release:`2.5.0 <26th November 2026>`
- :feature:`82` ``get_ticket_audits`` yields a ticket's audits (``TicketAudit``): who made each update, when, and the events it made, a field's old and new value among them, and Zendesk's ``metadata`` for the update as sent. ``get_ticket_audits_page`` returns one page for callers that page themselves. Audits need the global ``read`` scope.
- :feature:`82` ``TicketComment`` carries ``html_body``, the comment as Zendesk formatted it.
- :release:`2.4.0 <25th November 2026>`
- :feature:`81` ``create_ticket`` takes ``email_ccs``, the addresses to copy on the ticket alongside the requester. A blank address or more than 48 of them is refused before any request.
- :release:`2.3.0 <18th November 2026>`
- :feature:`77` ``get_incremental_tickets_page`` takes ``include_deleted`` to keep deleted tickets (spam among them) in the export, and ``Ticket.status`` can now be ``deleted``.
- :release:`2.2.0 <9th November 2026>`
- :feature:`73` ``download_attachment`` returns an attachment's bytes, and ``Attachment`` now carries its ``content_type`` and ``size``. Private attachments need the ``ticket_attachments:read`` scope.
- :release:`2.1.0 <9th November 2026>`
- :feature:`72` ``Ticket`` now carries ``subject``, ``description``, ``priority``, ``requester_id``, ``submitter_id``, ``assignee_id``, ``group_id`` and ``collaborator_ids``, and ``TicketComment`` carries ``author_id`` and ``created_at``. All are optional, so existing callers are unaffected.
- :feature:`72` ``get_users`` loads up to 100 users by id in one request, returning the new ``User`` model.
- :feature:`72` ``get_incremental_tickets_page`` returns one page of Zendesk's cursor-based incremental ticket export (``IncrementalTicketPage``). The caller starts from a time, then follows ``after_cursor``. Deleted tickets are left out.
- :release:`2.0.0 <31st October 2026>`
- :feature:`60` ``update_ticket`` takes an optional ``updated_stamp`` for Zendesk safe updates and raises ``TicketUpdateConflictError`` when the ticket changed in the meantime. ``Ticket`` now has ``updated_at``.
- :feature:`60` ``get_ticket_comments`` is now a generator that yields comments and requests each further page only when the caller iterates to it, instead of returning the first page as a list. ``get_ticket_comments_page`` returns one page for callers that page themselves.
- :release:`1.0.0 <1st September 2026>`
- :feature:`55` Add requester identity, tags, group routing, external IDs, and idempotency keys to ``create_ticket``. Requester email and name are now required.
- :feature:`51` Authenticate with the OAuth client credentials grant. ``ZendeskServices`` now takes ``client_id``, ``client_secret``, and ``scope`` instead of ``username`` and ``password``.
- :release:`0.1.0 <27th June 2025>`
- :feature:`-` Initial release
