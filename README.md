# add-function-reset-draft-10
function resetMyGarage() external override {
        delete garages[msg.sender];
    }
