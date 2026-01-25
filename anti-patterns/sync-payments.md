# Anti-Pattern: Synchronous Payment Processing

## The Mistake

Making payment API calls synchronously in the request/response cycle.

```javascript
// Dangerous: Synchronous payment in HTTP request
app.post('/checkout', async (req, res) => {
  const result = await stripe.charges.create({...}); // 2-30 second timeout risk
  if (result.success) {
    await saveOrder(req.body);
    res.json({ success: true });
  }
});
```

## Why It's Dangerous

1. **Timeout = Unknown State**
   - HTTP request times out after 30 seconds
   - Did the payment go through? You don't know
   - Customer retries → potential double charge

2. **Provider Latency**
   - Payment providers can be slow (2-10 seconds normal)
   - Spike in traffic = thread pool exhaustion

3. **No Retry Capability**
   - Network blip = failed payment
   - Customer must retry manually

## The Fix

Use async processing with idempotency:

```javascript
// Better: Async with idempotency
app.post('/checkout', async (req, res) => {
  const orderId = generateOrderId();

  // Save order immediately with "payment_pending" status
  await saveOrder({ ...req.body, orderId, status: 'payment_pending' });

  // Queue payment for async processing
  await paymentQueue.send({
    orderId,
    idempotencyKey: orderId, // Same order = same payment
    ...paymentDetails
  });

  // Return immediately
  res.json({ orderId, status: 'processing' });
});

// Background worker handles payment
paymentWorker.on('message', async (job) => {
  const result = await processPaymentWithRetry(job);
  await updateOrderStatus(job.orderId, result);
  await notifyCustomer(job.orderId, result);
});
```

## Related Pattern

See: [Payment Orchestration](../patterns/payment-orchestration/)
