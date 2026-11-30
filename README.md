# NTT DATA Payment Services Plugin for WooCommerce

This plugin integrates NTT DATA Payment Services with WooCommerce, enabling merchants to accept payments through various methods including credit/debit cards, net banking, UPI, and digital wallets.

## Table of Contents

- [Description](#description)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Description

The NTT DATA Payment Services plugin extends WooCommerce by adding a secure payment gateway that allows customers to pay using multiple payment methods. It seamlessly integrates with the WooCommerce checkout process and provides a smooth payment experience for both merchants and customers.


## Features

- Accept payments via Credit Cards, Debit Cards, Net Banking, UPI, and Digital Wallets
- Secure payment processing with encryption
- Seamless integration with WooCommerce checkout
- Support for High-Performance Order Storage (HPOS)
- Compatibility with WooCommerce Cart & Checkout Blocks
- Detailed logging for debugging and monitoring

## Requirements

- WordPress 5.0 or higher
- WooCommerce 8.0 or higher
- PHP 7.4 or higher
- SSL certificate for secure transactions
- NTT DATA Payment Services merchant account

## Installation

1. Download the plugin files and upload them to the `/wp-content/plugins/woocommerce-nttdatapay` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Navigate to WooCommerce > Settings > Payments and configure the NTT DATA Payment Services settings

## Configuration

After activation, you'll need to configure the plugin with your NTT DATA Payment Services credentials:

1. Go to WooCommerce > Settings > Payments
2. Find "NTT DATA Payment Services" in the payment gateways list
3. Click "Manage" to configure the settings:
   - **Enable/Disable**: Check to enable the payment gateway
   - **Activate debug mode**: Enable logging for troubleshooting
   - **Merchant Id**: Your unique merchant identifier provided by NTT DATA Payment Services
   - **Client Secret**: API secret key provided by NTT DATA Payment Services
   - **Request Encryption Key**: Encryption key for request data
   - **Response Encryption Key**: Encryption key for response data
   - **Product ID**: Product identifier provided by NTT DATA Payment Services
   - **OAuth URL**: OAuth endpoint URL
   - **Order URL**: Order processing endpoint URL
   - **JSON CDN Link**: CDN link for payment form assets

All sensitive credentials must be obtained from the NTT DATA Payment Services team.

## How It Works

1. **Order Creation**: When a customer places an order, the plugin generates a payment request with order details.
2. **Authentication**: The plugin authenticates with NTT DATA Payment Services using OAuth to obtain an access token.
3. **Order Processing**: The order details are encrypted and sent to NTT DATA Payment Services's Order API.
4. **Payment Token Generation**: NTT DATA generates a unique payment token (atomTokenId) for the transaction.
5. **Customer Redirect**: The customer is redirected to the NTT DATA payment page with the payment token.
6. **Payment Processing**: The customer completes the payment on the secure NTT DATA payment page.
7. **Response Handling**: NTT DATA sends the payment response back to the store.
8. **Order Update**: The plugin processes the response and updates the order status accordingly.

## Security

This plugin implements several security measures:

- **Data Encryption**: All communication with NTT DATA Payment Services is encrypted using provided encryption keys
- **SSL/TLS**: All API communications are conducted over HTTPS with proper certificate verification
- **Secure Authentication**: OAuth 2.0 authentication for API access
- **PCI Compliance**: Payment data is processed directly by NTT DATA Payment Services, ensuring PCI compliance
- **Logging**: Optional detailed logging for security monitoring and audit trails

## Troubleshooting

### Common Issues

1. **Payment Gateway Not Showing**: 
   - Ensure WooCommerce is installed and activated
   - Verify plugin is properly activated
   - Check that SSL certificate is properly configured

2. **Payment Failures**:
   - Check API credentials in plugin settings
   - Enable debug mode to review error logs
   - Verify network connectivity to NTT DATA Payment Services endpoints

3. **Missing Redirect**:
   - Confirm webhook settings with NTT DATA Payment Services
   - Check WordPress permalinks are properly configured
   - Verify return URLs in NTT DATA Payment Services dashboard

### Debug Mode

Enable debug mode in the plugin settings to capture detailed logs:
- Logs can be viewed in WooCommerce > Status > Logs
- Look for entries with source "ndps-logs"
- Logs contain sensitive information - disable in production

## Support

For issues related to this plugin, please contact:
- NTT DATA Payment Services Technical Support
- Email: support@nttdatapay.com

### Developer Resources

- Plugin source code is available in the `/wp-content/plugins/woocommerce-nttdatapay` directory
- Customization should be done via child themes or custom plugins
- Extensive logging is available through the built-in WooCommerce logger

## Changelog

### 8.2
- Updated compatibility with WooCommerce 8.x
- Enhanced security and encryption handling
- Improved logging mechanisms
- Better error handling and user feedback
- Added support for modern WooCommerce features

## License

This plugin is distributed under the terms of the GNU General Public License v3.0.

## Author

**NTT DATA Payment Services**
- Website: https://www.nttdatapay.com
- Support: contact the NTT DATA Payment Services team for merchant account setup and technical support