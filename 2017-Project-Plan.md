This is where I keep notes on what needs to get done this year, well, at least the big things.

## Patient Record Maintenance

This focuses on three supplements: Metadata Update, Delete Metadata, Delete Documents

On **Metadata Update** - the supplement needs major work to ready it for final text later this year. Now that the REDOC effort has laid in some supporting work it might be possible to finally clean up MU. While it is not possible to list all the things it needs, here are some highlights. The work is structured as a collection of separate requests that can be encoded in a transaction.  We have not yet found a decent way to convey this structure in documentation. Next is the structure of the separate requests.  They are documented sections: preconditions, trigger, postconditions etc.  They are easy enough to understand in isolation but very hard to comprehend when used together.  They need to be linked and supported with lots of examples. The rules for the separate requests are supported by a collection of common rules and conditions. These need to be reformulated/reorganized.  Publication: August

on **Delete Metadata** - this shares a lot of structure with Metadata Update in that there is common metadata information model that must be maintained and validated against.  Much of the description of this model is through non-normative diagrams in the TF. For Delete and Update Metadata to be feasible this needs formalizing.  How much is not yet determined.  

On **Delete Documents** - this is a separate work that is rather simple and will need little effort at the profile level.