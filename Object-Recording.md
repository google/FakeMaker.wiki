FakeMaker records an array of objects with integer valued properties named `_fake_object_ref` giving the index into the array of other objects. When the FakePlayer is created, the array is used to create an object tree.

Functions in the object tree (methods) are marked as `_fake_function: true`; these slots are then created with a copy of the recording `replay()` function and all the (fake) properties from the input object tree are copied onto the function object. This is how FakeMaker supports functions with properties.

Recorded objects can have non-trivial (that is not Object or Function) proto chains. In these cases, the recorded object`s `__proto__` object set into the object array and that index is assigned to a property `_fake_proto_`. In FakePlayer, the proto chain is reconstructed from these indexes. Of course this FakePlayer proto contains fake properties and replay functions instead of DOM properties and DOM functions. 

