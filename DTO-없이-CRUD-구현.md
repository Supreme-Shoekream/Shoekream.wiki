# CREATE
`@Transactional
    public Header<Address> create(Header<Address> request){
        Long memberIdx = 11L;
        Address addressRequest = request.getData();
        Address address = Address.builder().name(addressRequest.getName()).hp(addressRequest.getHp())
                .zipcode(addressRequest.getZipcode()).address1(addressRequest.getAddress1()).address2(addressRequest.getAddress2())
                .memberIdx(memberIdx).addressBasic(addressRequest.isAddressBasic()).build();
        // Long memberIdx = session.getAttribute("idx")
        Address newAddress =addressRepository.save(address);
        return Header.OK(newAddress);
    }`
# READ
# UPGRADE
# DELETE