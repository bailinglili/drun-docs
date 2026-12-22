# Product and Promotion Management

The management platform provides product, voucher, and discount management. Administrators can maintain product SKUs, create and distribute vouchers, and configure user or platform discounts.

## Open the Management Pages

Sign in to the management platform and open **Product Management** in the sidebar. The pages are grouped under product management, voucher management, and discount management. Available menu items depend on the platform configuration.

## Product Management

Manage SKUs by product type:

- **Container Management**: container instance SKUs.
- **File Storage**: file storage SKUs.
- **Local Disk**: local disk SKUs.
- **MaaS**: MaaS SKUs.
- **Model Deployment**: model deployment SKUs.

![Product management list](./images/product-management.png){width=1200px}

Select a product type to view and search its SKU list. Common columns include SKU ID, region, specification, price, billing type, display order, and status. Click **Add** to create a SKU, or use a row's action menu to edit, list, or unlist an existing SKU. Fields vary by product type; follow the form shown on the page.

## Voucher Management

### Create a Voucher

Go to **Voucher Management → Vouchers** and click **Create Voucher**. Set the amount, quantity, validity, and applicable scope. You can limit a voucher by region, product, or SKU. Leaving a scope unselected applies it to all regions, products, or SKUs, as indicated by the form.

The user list is optional:

- Select users to create vouchers and activate them for those users.
- Leave the list empty to create vouchers without activating them. You can assign or activate them later.

### Manage Voucher Groups

Go to **Voucher Management → Voucher Groups** and click **Create Voucher Group**. Enter a name and type, then set the amount, quantity, validity, and applicable scope. After creation, you can add vouchers to the group or activate its vouchers for a user. Before deleting a group, review the impact on its vouchers.

### View and Manage Vouchers

The voucher list shows activation status, applicable scope, amount, balance, and validity dates. Depending on a voucher's current status, you can activate, suspend, or resume it.

## Discount Management

### User Discounts

Go to **Discount Management → User Discounts** to create a discount rule. Set the main account or user, applicable SKU, discount coefficient, and schedule. You can enable, disable, edit, or delete rules from the list.

### Platform Discounts

Go to **Discount Management → Platform Discounts** to create a discount for selected product SKUs. Configure the effective region, billing method, discount coefficient or tiered discount, and start and end times. Platform discounts can be edited or deleted.

!!! note

    Product prices, voucher scope, and discount rules affect purchases or billing. Review the configuration before saving changes and follow your organization's change process.
