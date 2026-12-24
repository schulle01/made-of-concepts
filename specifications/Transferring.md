# Transferring

## Purpose

Track delivery of exactly the selected content to its intended destination without mistaking a started upload or a storage confirmation for a recipient's receipt.

## Principle

A sender starts an upload of a signed form. The connection drops. The sender records uncertainty and checks the destination, which confirms storage of that form. The transfer still lacks a receipt. The recipient confirms delivery, and a delayed timeout leaves that confirmation intact.

## Types

```types
external Dispatch
  One delivery attempt, reused for retries of its messages.
external Content
  The exact immutable selection approved for transfer.
external Destination
  The intended endpoint and recipient.
Status is STARTED or UNCERTAIN or STORED or DELIVERED or NOT_SENT
  The most conclusive delivery information held so far.
Observation is TIMEOUT or STORAGE or RECEIPT or NO_DELIVERY
  Uncertainty, confirmed storage, confirmed receipt or conclusive absence of any delivery or storage.
```

## State

```state
a set of Transfers with
  a unique dispatch Dispatch
  a content Content
  a destination Destination
  a status Status

Rule: Content and destination are fixed. DELIVERED and NOT_SENT are final. A receipt also establishes storage.
Rule: A timeout never removes a confirmation. Actions check and change state atomically. Refusals change nothing.
```

## Actions

```actions
begin(dispatch: Dispatch, content: Content, destination: Destination, approved: Flag) : returns (transfer: Transfer)
  where dispatch already has a transfer with that content and destination
  then
    bind transfer to that transfer
    returns transfer
  where dispatch already has a transfer with different content or destination
  then
    refuses DISPATCH_CONFLICT "This dispatch already identifies a different transfer."
  where dispatch is new and approved is false
  then
    refuses NOT_APPROVED "Approve the content and destination first."
  where dispatch is new and approved is true
  then
    create transfer with dispatch, content, destination and status STARTED
    returns transfer

observe(dispatch: Dispatch, content: Content, destination: Destination, observation: Observation) : returns (status: Status)
  where dispatch is unknown or its content or destination differs
  then
    refuses WRONG_TRANSFER "The observation does not match that dispatch."
  where dispatch matches and observation is NO_DELIVERY and status is either STORED or DELIVERED
  then
    refuses CONTRADICTORY_ABSENCE "Storage or receipt is already confirmed."
  where dispatch matches and status is NOT_SENT and observation is either STORAGE or RECEIPT
  then
    refuses CONTRADICTORY_DELIVERY "The dispatch was confirmed absent."
  where dispatch matches and observation is TIMEOUT
  then
    change STARTED to UNCERTAIN and leave every other status intact
    bind status to the resulting status
    returns status
  where dispatch matches and observation is STORAGE and status is not NOT_SENT
  then
    retain DELIVERED if already reached, otherwise set status to STORED
    bind status to the resulting status
    returns status
  where dispatch matches and observation is RECEIPT and status is not NOT_SENT
  then
    set status to DELIVERED and bind status to DELIVERED
    returns status
  where dispatch matches and observation is NO_DELIVERY and status is one of STARTED, UNCERTAIN or NOT_SENT
  then
    set status to NOT_SENT and bind status to NOT_SENT
    returns status
```

## Queries

```queries
_get(dispatch: Dispatch) : optional (transfer: Transfer, content: Content, destination: Destination, status: Status)
  Returns the transfer, selected content, endpoint and current status. No row for an unknown dispatch.
```
