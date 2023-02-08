# Subscription - Reactivate Ticket

The following example showing how to reactivate a ticket and add the reactivated one to your list. When a user not using the app frequently and the subscription was reordered multiple times without reactivating the ticket, it is useful to check if the new ticket can be reactivated again.

```kotlin

var ticketList: ArrayList<MobilityboxTicket> = arrayListOf<MobilityboxTicket>(...) // array with a list of tickets

fun reactivateTicket(ticket: MobilityboxTicket, completion: (MobilityboxTicket) -> Unit) {
    ticket.reactivate({ reactivatedTicketCode ->
            reactivatedTicketCode.fetchTicket({ reactivatedTicket ->
                completion(reactivatedTicket)
                reactivateTicket(reactivatedTicket, completion) // try to reactivate the reactivated Ticket again
            })
    })
}

ticketList.forEach { ticket ->
    reactivateTicket(ticket) { reactivatedTicket ->
        ticketList.add(reactivatedTicket)
    }
}

```