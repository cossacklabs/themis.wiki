# What is Secure Comparator

Secure Comparator is Zero-Knowledge Proof based protocol, based on OTR SMP implementation, but ported to ECC domain. Secure Comparator allows two parties to compare shared secret, without revealing it to potentially dishonest party. 

## Secure Comparator in-depth

To study security/cryptography details, you might want to consult our whitepaper on Comparator's development and cryptographic protocol, [here](https://cossacklabs.com/files/secure-comparator-paper-rev12.pdf). 

## Secure Comparator use-cases

- **Interactive authentication**: 
- **OTP reinforcement**: 
- **Request authentication**: 

# Secure Comparator availability in Themis

Being recently introduced into mainline Themis code, Secure Comparator has yet to get all shine and polish other objects do have, however it is already available in Go, C++, Ruby, Python, NodeJs, Java, Objective-C wrappers. Examples are coming closer to 0.9.5, which is considerably soon.

# Secure Comparator usage example

```
themis_status_t err;
secure_comparator_t *ctx = secure_comparator_create();
/* Specify data to compare */
err = secure_comparator_append_secret(ctx, secret_data, secret_data_len);
/* You can call this function more than once to append data, before you start comparing */
/* err = secure_comparator_append_secret(ctx, secret_data, secret_data_len); */
/* if you are an initiator, start the protocol (responders skip this call) */
err = secure_comparator_begin_compare(ctx, data_to_send, data_to_send_len);
/* and send data_to_send to your peer */
/* receive data from your peer */
err = secure_comparator_proceed_compare(ctx, received_data, received_data_len, data_to_send, data_to_send_len);

while ((THEMIS_SCOMPARE_SEND_OUTPUT_TO_PEER == err) && (THEMIS_SCOMPARE_NOT_READY == secure_comparator_get_result(ctx))
{
    /* send data_to_send to you peer */
    /* receive back peer's response */
    err = secure_comparator_proceed_compare(ctx, received_data, received_data_len, data_to_send, data_to_send_len);
}

switch (secure_comparator_get_result(ctx)):
{
    case THEMIS_SCOMPARE_MATCH:
        /* your secret data matches your peer's secret data */
        if (THEMIS_SCOMPARE_SEND_OUTPUT_TO_PEER == err)
        {
                /* you are responder, send the final data_to_send to initiator for him to be able to complete compare */
        }
        break;

    case THEMIS_SCOMPARE_NO_MATCH:
        /* your secret data does not match your peer's secret data */
        break;

     default:
        /* some error happened? Please, submit a bug... */
}
```
